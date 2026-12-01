# Shogun Flows

Sequence diagrams for the four flows a user meets first. The [container diagram](03-containers.md) shows _who_ talks to whom. These show _in what order_ and _carrying what_. Participants use the same names as the container diagram, and every message lands on an arrow that exists there.

Each request ends with `[protocol · credential]`. The credential is one of: **none**, **registration secret**, **Firebase login token**, **server credential**, or **server pass**.

---

## Flow A - Claiming a server

### Steps

1. The Shogun Server starts with no credential file. It makes a random **registration secret** and keeps it in memory.
2. The Server calls **registerServer** with its ID, its name, and a _hash_ of the registration secret.
3. Hub Functions refuses if this address has asked for too many claims, or if the ID already belongs to a claimed server.
4. Otherwise it saves a **serverClaims** document holding hashes of the claim code and the registration secret, expiring in 30 minutes, and returns the claim code.
5. The Server prints the claim code to its console and log. The owner reads it there.
6. Every 5 seconds, the Server asks **getClaimStatus** "has my code been claimed?", sending the raw registration secret to prove it's the same Server that registered. The answer is "pending". If 30 minutes pass, it goes back to step 2 and prints a new code.
7. Meanwhile, the owner (already signed in, see Flow B) chooses **Add a server I own** in Shogun Web and types the code.
8. Shogun Web calls **claimServer** with the code and the owner's Firebase login token.
9. Hub Functions looks the claim up by the code's hash. A mistyped, expired, or already-used code gets "not-found".
10. In **one transaction**, it checks again that no server with this ID exists, then creates the server document, the owner's member document, and a **serverSecrets** document holding the _hash_ of a new server credential. It marks the claim as claimed and parks the _raw_ credential on it.
11. Shogun Web shows the new server.
12. The Server's next getClaimStatus finds the claim claimed. Hub Functions deletes the claim (and the raw credential with it) and returns the credential and the owner's UID, **once**.
13. The Server saves the credential to its data folder, adds the owner as the first local Member, and starts heartbeats (Flow D).

### Diagram

```mermaid
---
title: Flow A - Claiming a server
---
sequenceDiagram
    autonumber
    actor OWN as Server Owner

    box rgba(128,128,128,0.20) User's browser
        participant WEB as Shogun Web
    end
    box rgba(17,104,189,0.25) Google's cloud, Firebase project
        participant FN as Hub Functions
        participant FS as Hub Database
    end
    box rgba(46,160,67,0.20) Owner's hardware
        participant SRV as Shogun Server
        participant DB as Server Database
    end

    %% ---------- 1. Register ----------
    Note over SRV: Starts with no credential file.<br/>Makes a registration secret:<br/>raw, in memory only
    SRV->>FN: registerServer(serverId, serverName, hash(registrationSecret))<br/>[HTTPS/JSON · none]
    FN->>FS: Does servers/{serverId} exist?
    FS-->>FN: Answer

    alt Too many claims from this address
        FN-->>SRV: 429 resource-exhausted
        Note over SRV: Logs it and retries later
    else The ID belongs to a claimed server
        FN-->>SRV: 409 already-exists
        Note over SRV: Logs it and stops claiming
    else New or unclaimed ID
        FN->>FS: Create serverClaims/{claimId}<br/>status pending, expires in 30 min
        Note over FS: Claim code: hash only<br/>Registration secret:<br/>hash only
        FN-->>SRV: 200 claim code "7KQ2M9XD"
    end

    SRV-)OWN: Prints the claim code [console and log]
    Note over SRV: The claim code is the<br/>only secret ever<br/>written to the log

    %% ---------- 2. Wait for the owner ----------
    loop Every 5 seconds while the claim is pending
        SRV->>FN: getClaimStatus(serverId, registrationSecret)<br/>[HTTPS/JSON · registration secret]
        FN->>FS: Find the claim by serverId AND hash(registrationSecret)
        FN-->>SRV: state: pending
        opt 30 minutes pass with no claim
            Note over SRV: Code expired.<br/>Calls registerServer again<br/>(arrow 1), prints a new code
        end
    end

    %% ---------- 3. Owner claims ----------
    Note over OWN,WEB: Already signed in (Flow B)
    OWN->>WEB: Add a server I own, types the code
    WEB->>FN: claimServer(code)<br/>[callable, HTTPS · Firebase login token]
    FN->>FS: Find the claim by hash(code)

    alt Code mistyped, expired, or already used
        FN-->>WEB: not-found
        WEB-->>OWN: "That code didn't work. Check the server's console."
    else Pending claim found
        critical One Firestore transaction
            FN->>FS: Check again: servers/{serverId} must not exist
            FN->>FS: Create servers/{serverId}<br/>owner, memberUids, membershipVersion 1
            FN->>FS: Create servers/{serverId}/members/{uid}, role owner
            FN->>FS: Create serverSecrets/{serverId}
            FN->>FS: Update the claim: claimed, ownerUid, pendingCredential
            Note over FS: serverSecrets:<br/>credential hash only<br/>Claim: RAW credential,<br/>until collected
        option servers/{serverId} was created in the meantime
            FN-->>WEB: already-exists
            WEB-->>OWN: "This server already has an owner."
        end
        FN-->>WEB: success
        WEB-->>OWN: Shows the new server
    end

    %% ---------- 4. Server collects its credential ----------
    SRV->>FN: getClaimStatus(serverId, registrationSecret)<br/>[HTTPS/JSON · registration secret]
    FN->>FS: Find the claim by serverId AND hash(registrationSecret)
    FN->>FS: Delete the claim (the raw credential goes with it)
    FN-->>SRV: state: claimed, credential, ownerUid
    Note over FN,SRV: Handed over once. Asking again returns "unknown"
    Note over SRV: Saves the credential in<br/>the data folder: RAW,<br/>owner-only permissions
    SRV->>DB: Add Member(firebaseUid = ownerUid, role Owner)
    Note over SRV: Health endpoint now<br/>shows the server ID.<br/>Starts heartbeats (Flow D)
```

### What each request carries

The **Arrow** column uses the diagram's numbers, which count every arrow, including those inside failure branches. The **Steps** list above has its own numbering.

| Arrow | Request        | From -> To                     | Credential                    | Why that one                                                                                           |
| ----- | -------------- | ------------------------------ | ----------------------------- | ------------------------------------------------------------------------------------------------------ |
| 1     | registerServer | Shogun Server -> Hub Functions | **None**                      | Nothing exists yet to prove. The rate limit and the "already claimed" check are what keep it safe.     |
| 9, 26 | getClaimStatus | Shogun Server -> Hub Functions | **Registration secret** (raw) | Proves this is the Server that registered. The server ID alone isn't secret, so it can't be the proof. |
| 13    | claimServer    | Shogun Web -> Hub Functions    | **Firebase login token**      | Says _which_ user becomes the owner. The function also requires a verified email.                      |

### What gets stored, and how

| Value                | Where                                                         | Raw or hash | How long                                                 |
| -------------------- | ------------------------------------------------------------- | ----------- | -------------------------------------------------------- |
| Registration secret  | Shogun Server's memory                                        | Raw         | Until the credential arrives (or the Server restarts)    |
| Registration secret  | serverClaims (Hub Database)                                   | Hash        | Until the claim is collected or expires                  |
| Claim code           | Server console and log                                        | Raw         | Forever, in the log. Harmless once used or expired.      |
| Claim code           | serverClaims                                                  | Hash        | Until the claim is collected or expires                  |
| Server credential    | serverSecrets (Hub Database)                                  | Hash        | For the server's life (until rotation, Phase 2A Step 7B) |
| Server credential    | serverClaims `pendingCredential`                              | **Raw**     | Seconds: from the claim until the Server's next poll     |
| Server credential    | Server data folder                                            | Raw         | For the server's life. Owner-only file permissions.      |
| Owner's Firebase UID | servers/{id}/members (Hub) and Member table (Server Database) | Plain       | For the server's life                                    |

### Decisions and open questions

- **The Server asks; it isn't told.** The Server sits behind the owner's router, so the Hub can't reach it. Polling is the only way the news can travel, which is why the `loop` is there.
- **The transaction checks again.** Step 3 and step 10 can be up to 30 minutes apart. Without the second check, two claims for the same ID could both succeed.
- **The raw credential sits in Firestore for a moment.** It has to wait somewhere between step 10 and step 12. Security Rules block all app access to serverClaims, and the claim is deleted on pickup, so the window is a few seconds.
- **Open: the hand-over can be lost.** If the claim is deleted (step 12) but the reply never reaches the Server (a network drop, or the Server crashes before saving), the Hub says "claimed" but the Server has no credential. Its next poll gets "unknown", and registerServer refuses the ID as already claimed. The way out today is Phase 2A Step 7B (owner revokes and re-claims). Worth deciding whether that's good enough, or whether the claim should be deleted only after the Server confirms it saved the credential.
- **Open: how does the Server know the code expired?** registerServer returns only the code, so the Server has to count 30 minutes itself. Returning `expiresAt` with the code would remove the guess.
- **Not a participant:** the Server's data folder appears in the threat model but not the container diagram, so it's a `Note` here rather than a column.

---

## Flow B - Signing in

### Steps

1. The account holder opens the Shogun web app. Shogun Web loads its files from Web Hosting, with no credential.
2. While the Firebase Auth SDK checks for a saved session, Shogun Web shows a loading screen, so pages don't flash.
3. **Returning user:** the SDK finds tokens saved in the browser. If the saved ID token has expired, it exchanges the refresh token for a new one. No sign-in page appears.
4. **New session:** Shogun Web shows the sign-in page, and the user enters an email and password.
5. The SDK sends them to Firebase Auth. A wrong email or password gets the same error whether or not the email has an account (email enumeration protection).
6. If they're correct, Firebase Auth returns an **ID token** (the "Firebase login token", valid for 1 hour) and a **refresh token** (valid until revoked). The SDK saves both in the browser's IndexedDB.
7. If the email isn't verified, Shogun Web shows a "check your inbox" page and stops there.
8. Otherwise Shogun Web reads the user's profile from Hub Database with the ID token. Security Rules decide what it may read.
9. Shogun Web shows "my servers" (Flow C).
10. About every hour while the app is open, the SDK exchanges the refresh token for a new ID token. If the refresh token has been revoked (password changed, account disabled or deleted), the SDK signs the user out.

### Diagram

```mermaid
---
title: Flow B - Signing in
---
sequenceDiagram
    autonumber
    actor ACC as Account Holder

    box rgba(128,128,128,0.20) User's browser
        participant WEB as Shogun Web
    end
    box rgba(17,104,189,0.25) Google's cloud, Firebase project
        participant HOST as Web Hosting
        participant AUTH as Firebase Auth
        participant FS as Hub Database
    end

    %% ---------- 1. Load the app ----------
    ACC->>WEB: Opens the Shogun web app
    WEB->>HOST: Get the app's files<br/>[HTTPS · none]
    HOST-->>WEB: HTML, JavaScript, CSS
    Note over WEB: Loading screen until<br/>the SDK reports whether<br/>a session is saved

    %% ---------- 2. Session or sign-in ----------
    alt Session saved from an earlier visit
        Note over WEB: SDK reads both tokens<br/>from IndexedDB
        opt The saved ID token has expired
            WEB->>AUTH: Exchange the refresh token for a new ID token<br/>[HTTPS · refresh token]
            AUTH-->>WEB: New ID token, valid 1 hour
        end
    else No saved session
        WEB-->>ACC: Sign-in page
        Note over ACC,WEB: Sign up, forgot password and<br/>email verification start<br/>here. Not drawn
        ACC->>WEB: Email and password
        WEB->>AUTH: signInWithEmailAndPassword<br/>[HTTPS · email and password]
        Note over AUTH: Password: hash only
        alt Wrong email or password
            AUTH-->>WEB: auth/invalid-credential
            WEB-->>ACC: "Email or password is incorrect."
            Note over AUTH,WEB: Same error whether or not the email has an account.<br/>Flow ends here, the user tries again
        else Correct
            AUTH-->>WEB: ID token, valid 1 hour, and refresh token
            Note over WEB: SDK saves both tokens<br/>in IndexedDB, RAW
        end
    end

    %% ---------- 3. Signed in ----------
    alt Email not verified, read from the ID token
        WEB-->>ACC: "Check your inbox" page, with a resend button
        Note over WEB: Flow ends here.<br/>Hub Functions refuse<br/>unverified users even<br/>if this page is skipped
    else Email verified
        WEB->>FS: Read users/{uid}<br/>[Firestore SDK · Firebase login token]
        Note over FS: Security Rules check<br/>request.auth before<br/>returning anything
        FS-->>WEB: Profile: display name, avatar
        WEB-->>ACC: My servers (Flow C)
        Note over WEB,AUTH: The ID token only ever goes to Google's cloud.<br/>Flow C swaps it for a server pass for Shogun Server
    end

    %% ---------- 4. Staying signed in ----------
    loop About every hour while the app is open
        WEB->>AUTH: Exchange the refresh token for a new ID token<br/>[HTTPS · refresh token]
        alt Refresh token still valid
            AUTH-->>WEB: New ID token, valid 1 hour
        else Revoked: password changed, account disabled or deleted
            AUTH-->>WEB: Error: token revoked or user disabled
            Note over WEB: SDK deletes both tokens<br/>from IndexedDB
            WEB-->>ACC: Sign-in page
        end
    end
```

### What each request carries

The **Arrow** column uses the diagram's numbers.

| Arrow | Request                    | From -> To                  | Credential               | Why that one                                                                                         |
| ----- | -------------------------- | --------------------------- | ------------------------ | ---------------------------------------------------------------------------------------------------- |
| 2     | Get the app's files        | Shogun Web -> Web Hosting   | **None**                 | The app's files are public. Nothing in them is secret.                                               |
| 8     | signInWithEmailAndPassword | Shogun Web -> Firebase Auth | **Email and password**   | The one moment the user proves who they are. Everything after runs on tokens.                        |
| 4, 16 | Exchange the refresh token | Shogun Web -> Firebase Auth | **Refresh token**        | Gets a fresh ID token without asking for the password again. Firebase Auth can refuse it if revoked. |
| 13    | Read users/{uid}           | Shogun Web -> Hub Database  | **Firebase login token** | Security Rules read the user's ID from it (`request.auth.uid`) to decide what they may see.          |

### What gets stored, and how

| Value         | Where                      | Raw or hash | How long                                                            |
| ------------- | -------------------------- | ----------- | ------------------------------------------------------------------- |
| Password      | Firebase Auth              | Hash        | Until the user changes it. Shogun's own code never stores it.       |
| ID token      | Browser IndexedDB          | Raw         | 1 hour, then replaced                                               |
| Refresh token | Browser IndexedDB          | Raw         | Until sign-out, or until Firebase Auth revokes it                   |
| Profile       | users/{uid} (Hub Database) | Plain       | For the account's life. No email or private data (Phase 2A Step 3). |

### Decisions and open questions

- **Signing in is almost all Firebase's code.** Steps 3, 5, 6 and 10 happen inside the Firebase Auth SDK. They're drawn anyway, because those arrows are where the tokens come from and where they can fail.
- **Shogun Server isn't in this flow.** The ID token is meant for Google's cloud only. Sending it to Shogun Server would let a dishonest owner reuse it against the Hub (Phase 4 lists it as a mistake to avoid). Flow C swaps it for a server pass.
- **Tokens in IndexedDB can be read by any script on the page.** A cross-site scripting bug, or a theme that could run code, would let an attacker copy the refresh token and stay signed in as the user. Now tracked in the Hub threat model as **Stolen Session Tokens** on Shogun Web ([threat model](04-threat-model.md)): themes stay data only, a Content-Security-Policy limits scripts, and user text is never rendered as HTML.
- **Hub Functions check for revoked sessions on every call.** Revoking stops the _refresh_ token, but an ID token already handed out stays valid until it expires. So every callable function asks the Admin SDK to check for revocation (Phase 2A Step 5). Security Rules can't do that check, so a revoked user can still _read_ Firestore for up to an hour. That's accepted: the reads are limited to what the user could already see.
- **The "check your inbox" page refreshes the token.** The ID token records whether the email was verified _when it was issued_. After the user clicks the link, the page reloads the user and gets a new ID token, or it would keep saying "not verified" (Phase 4 Step 5).
- **Sessions survive closing the browser.** The SDK's default local persistence keeps users signed in until they sign out (Phase 4 Step 5).
- **Not drawn: Google sign-in.** It opens a popup to Google's own sign-in page, and Google isn't in the container diagram. After the popup closes, everything from arrow 11 onward is the same.
- **Not drawn: sign up, password reset and email verification.** Each is short and almost all handled by Firebase Auth. A note on the sign-in page marks where they start.

---

## Flow C - Opening a server

### Steps

1. The member (already signed in, Flow B) opens **My servers**. Shogun Web listens to Hub Database for servers whose member list includes them, using the Firebase login token. Security Rules return only those servers.
2. Each server shows a status dot. If its status is offline, or its last heartbeat is more than 6 minutes old, it shows "Offline since …".
3. The member picks a server. If it's offline, Shogun Web warns that it can usually only be reached from its home network, and lets the member try anyway.
4. Shogun Web now does two things **at the same time**: it gets a server pass (steps 5–6) and looks for a working address (steps 7–8). Neither needs the other's result.
5. Shogun Web calls **getServerPass** with the Firebase login token. Hub Functions asks Firebase Auth whether the session was revoked (Phase 2A Step 5), then checks that the caller is in the server's member list. Either failure gets an error, and the member sees a message.
6. Hub Functions signs a **server pass** with the private key: audience = this server's ID, subject = the member's UID, role, valid **12 hours**. Shogun Web saves it in this tab's **sessionStorage**, under the user's UID and the server's ID.
7. Shogun Web tries the server's **HTTPS** addresses, local-network ones first, calling the health endpoint with no credential and a 3-second limit. It skips `http://` addresses (the browser would block them), and warns before Chrome's local-network prompt.
8. The first address that answers with this server's ID wins, and Shogun Web saves it next to the pass. If none does, Shogun Web shows the connection test page with the reason for each address. After a reload, a saved pass that hasn't expired is reused, and the saved address is tried first.
9. Once it has both a pass and an address, Shogun Web calls the Server's API (the home screen) with the server pass in the Authorization header. Every request travels through the remote access network.
10. If the Server doesn't have the Hub's public keys yet, it fetches them from Web Hosting (JWKS).
11. The Server checks the pass's signature, issuer, audience and expiry. A bad or expired pass gets 401, and Shogun Web gets a new pass and retries once.
12. The Server looks the member up in its **local member list**. Missing or Removed gets 403.
13. Otherwise the Server returns the home screen, filtered by the member's permissions, and the dashboard appears. Pressing play streams media straight from the Server.

### Diagram

```mermaid
---
title: Flow C - Opening a server
---
sequenceDiagram
    autonumber
    actor MEM as Member

    box rgba(128,128,128,0.20) User's browser
        participant WEB as Shogun Web
    end
    box rgba(17,104,189,0.25) Google's cloud, Firebase project
        participant HOST as Web Hosting
        participant FN as Hub Functions
        participant AUTH as Firebase Auth
        participant FS as Hub Database
    end
    box rgba(46,160,67,0.20) Owner's hardware
        participant SRV as Shogun Server
        participant DB as Server Database
    end

    %% ---------- 1. My servers ----------
    Note over MEM,WEB: Already signed in (Flow B).<br/>Owners are members too
    MEM->>WEB: Opens My servers
    WEB->>FS: Listen: servers where memberUids contains my UID<br/>[Firestore SDK · Firebase login token]
    Note over FS: Security Rules return<br/>only servers the<br/>user belongs to
    FS-->>WEB: Name, owner, status, addresses, last heartbeat.<br/>Then live updates
    WEB-->>MEM: Server list with status dots

    alt Online
        MEM->>WEB: Picks a server
    else Offline: status offline, or last heartbeat over 6 minutes ago
        WEB-->>MEM: "Offline since 9:42 PM"
        MEM->>WEB: Picks it anyway
        WEB-->>MEM: Warning: "Shogun can't reach this server.<br/>If you're on its home network, you can still try."
        MEM->>WEB: Try anyway
        Note over MEM,WEB: Usually only works from<br/>the server's home network
    end

    Note over WEB: Reloaded tab: a saved,<br/>unexpired pass is reused.<br/>The saved address<br/>is tried first
    par Get a server pass
        WEB->>FN: getServerPass(serverId)<br/>[callable, HTTPS · Firebase login token]
        FN->>AUTH: Was this session revoked?<br/>[Admin SDK · checkRevoked]
        AUTH-->>FN: Answer
        FN->>FS: Read servers/{serverId} and members/{uid}
        FS-->>FN: memberUids, role, display name

        alt Session revoked
            FN-->>WEB: unauthenticated
            WEB-->>MEM: Sign-in page
            Note over MEM,WEB: Flow ends here
        else Not in memberUids
            FN-->>WEB: permission-denied
            WEB-->>MEM: "You're not a member of this server."
            Note over MEM,WEB: Flow ends here
        else Member
            Note over FN: Signs with the private key<br/>from Secret Manager, ES256.<br/>audience = serverId<br/>subject = UID<br/>plus role, name, unique ID
            FN-->>WEB: Server pass, valid 12 hours
            Note over WEB: Pass saved RAW in this<br/>tab's sessionStorage,<br/>per user and server.<br/>Renewed 10 minutes<br/>before it expires
        end
    and Find a working address, at the same time
        Note over WEB: Skips http:// addresses:<br/>browsers block them<br/>from an HTTPS page.<br/>Explains Chrome's<br/>local-network prompt<br/>before it appears
        loop Each HTTPS address, local network first, until one answers
            WEB->>SRV: GET /api/v1/health, 3-second limit<br/>[HTTPS · none]
            alt Answers with this server's ID
                SRV-->>WEB: 200, id, name, version
                Note over WEB: Uses this address.<br/>Stops trying
            else Different ID, no answer, or blocked by the browser
                Note over WEB: Notes the reason:<br/>wrong server, timeout,<br/>CORS, certificate, or<br/>local network permission
            end
        end
    end

    opt No address worked
        WEB-->>MEM: Connection test page, with the reason for each address
        Note over MEM,WEB: Flow ends here
    end

    %% ---------- 4. Call the Server ----------
    Note over WEB,SRV: Every Shogun Web -> Shogun Server request travels through<br/>the remote access network: Tailscale or the owner's domain
    WEB->>SRV: GET home screen<br/>[HTTPS/JSON · server pass]

    opt The Hub's public keys aren't cached, or the key ID is new
        SRV->>HOST: GET JWKS<br/>[HTTPS · none]
        HOST-->>SRV: Public keys
        Note over SRV: Keys cached<br/>in memory
    end

    Note over SRV: Checks the signature,<br/>issuer, audience = this<br/>server's ID, and expiry,<br/>with 1 minute of clock skew

    alt Pass invalid or expired
        SRV-->>WEB: 401
        Note over WEB: Drops the cached pass,<br/>gets a new one with<br/>getServerPass,<br/>and retries once
    else Pass valid
        SRV->>DB: Find Member where firebaseUid = pass subject
        DB-->>SRV: Member, role, permissions
        alt Member missing or Removed
            SRV-->>WEB: 403
            WEB-->>MEM: "You don't have access to this server anymore."
        else Active member
            SRV-->>WEB: 200, home screen filtered by permissions
            WEB-->>MEM: Dashboard
            Note over MEM,SRV: Pressing play streams media straight from Shogun Server
        end
    end
```

### What each request carries

The **Arrow** column uses the diagram's numbers.

| Arrow | Request                    | From -> To                     | Credential               | Why that one                                                                                                                         |
| ----- | -------------------------- | ------------------------------ | ------------------------ | ------------------------------------------------------------------------------------------------------------------------------------ |
| 2     | Listen to my servers       | Shogun Web -> Hub Database     | **Firebase login token** | Security Rules use it to return only the user's own servers.                                                                         |
| 10    | getServerPass              | Shogun Web -> Hub Functions    | **Firebase login token** | Says who is asking. The pass is made for that user and that server only.                                                             |
| 11    | Revocation check           | Hub Functions -> Firebase Auth | **Admin SDK**            | Runs with the function's own Google identity. Catches sessions revoked within the last hour, which the login token alone can't show. |
| 20    | Health check               | Shogun Web -> Shogun Server    | **None**                 | Only answers "is this the right server, and is it up?" It reveals the server ID, name and version, nothing private.                  |
| 23    | Home screen (any API call) | Shogun Web -> Shogun Server    | **Server pass**          | Made for this server only (audience), so a dishonest owner can't reuse it anywhere else. The Firebase login token never goes here.   |
| 24    | GET JWKS                   | Shogun Server -> Web Hosting   | **None**                 | Public keys are meant to be public. They can check a pass, but not make one.                                                         |

### What gets stored, and how

| Value                    | Where                                 | Raw or hash | How long                                                                              |
| ------------------------ | ------------------------------------- | ----------- | ------------------------------------------------------------------------------------- |
| Pass signing private key | Secret Manager                        | Raw         | Until rotated. Only getServerPass can read it (Phase 2A Step 8).                      |
| Server pass              | This tab's sessionStorage             | Raw         | Up to 12 hours, renewed 10 minutes early. Deleted on sign-out or when the tab closes. |
| Working address          | This tab's sessionStorage             | Plain       | Until sign-out or the tab closes                                                      |
| Hub's public keys        | Shogun Server's memory                | Plain       | Refreshed when an unknown key ID appears                                              |
| Member list              | Server Database (synced from the Hub) | Plain       | Kept in sync by heartbeats (Flow D). Removed members stay as Removed rows.            |

### Decisions and open questions

- **Two different tokens on purpose.** The Firebase login token proves who you are to Google's cloud. The server pass proves it to one Server only. A Server that saw login tokens could reuse them against the Hub, so it never gets one.
- **The Server checks its own member list on every request.** A pass stays valid for 12 hours, but a removed member is refused within about 2 minutes, as soon as the next heartbeat syncs the list (Flows D and F). That's why the member lookup comes _after_ the pass check.
- **401 retries, 403 doesn't.** A 401 means the pass itself is bad or expired, so a new pass can fix it. A 403 means the Server doesn't accept this person, and a new pass won't change that.
- **An "Offline" server can still be opened, with a warning.** When the owner's home internet is down, the Hub shows the server as offline, but people _on its home network_ can still reach it (architecture.md §6). The app can't tell whether the member is on that network, so it simply lets them try, and the address check finds out. getServerPass still works, because only the owner's internet is down. One side effect: while the Server can't send heartbeats, it can't sync its member list either, so someone removed during the outage keeps access until it reconnects. They would also need to be on the owner's home network, so this is accepted.
- **The pass and the working address are kept in sessionStorage.** Reloading the tab then needs no getServerPass call, and still works during a Firebase outage, as architecture.md §6 promises. Saving the address matters as much as the pass: after a reload, the server's addresses would otherwise come from Firestore, which can't be reached during an outage. The added risk is small: a script on the page could read the pass, but such a script could already read the refresh token in IndexedDB, which is worth far more (see Stolen Session Tokens). Not localStorage, because a 12-hour pass shouldn't outlive the tab on a shared computer. Entries are saved per user and **deleted on sign-out**, so the next person in that tab can't use them (Phase 4 Step 7).
- **The pass and the address are fetched at the same time** (the `par` block). They don't depend on each other, so opening a server takes as long as the slower of the two, not both added together. That matters most when the first address times out after 3 seconds.
- **Container diagram updated to match.** The Hub Functions -> Firebase Auth arrow now also says "checks for revoked sessions", and **Secret Manager** (holding the pass signing key) is now in it, read only by Hub Functions. It's still a `Note` here, to keep the number of columns down.
- **Not a participant: the remote access network.** Every Shogun Web -> Shogun Server arrow passes through it, as in the container diagram. Drawing it as a column would double every arrow without adding information, so it's a `Note`.

---

## Flow D - Heartbeats

### Steps

1. A claimed Shogun Server (Flow A) loads its server credential from the data folder and starts a background heartbeat.
2. Every **2 minutes**, and right away when its status changes (Scanning, Busy, Warning), it calls **heartbeat** with its status, addresses and version, carrying the server credential. Heartbeats are never less than **30 seconds** apart.
3. Hub Functions reads the credential hash from serverSecrets, and the server document for its membership version, and compares the hashes. During a rotation grace period it also accepts the previous hash (Phase 2A Step 7B).
4. **Hub unreachable:** the Server logs a warning, waits twice as long before the next try (up to 15 minutes), and keeps serving media normally.
5. **Credential refused** (the owner revoked it): the Server stops heartbeats and prints a new claim code, going back to Flow A. It keeps serving media with the member list it already has.
6. **Credential accepted:** Hub Functions updates the server document (status, addresses, version, and the last heartbeat time, taken from Google's clock) and replies with the **membership version**.
7. Every Shogun Web with that server on screen gets the change through its Firestore listener (opened in Flow C), and the status dot updates.
8. If the membership version differs from the one the Server saved, it downloads the member list with the server credential and updates its local Member table: new members get default permissions, and missing ones become Removed, and their streams stop (Flow F).
9. **When heartbeats stop** (a crash, a power cut, or the owner's internet going down), nobody is told. Shogun Web works it out itself: while the server list is on screen, it re-checks every minute, and once the last heartbeat is more than **6 minutes** old, it shows "Offline since …".
10. A scheduled function runs every **5 minutes** and sets the stored status of those servers to offline, so the Hub's data catches up, at most about 11 minutes after the last heartbeat.

### Diagram

```mermaid
---
title: Flow D - Heartbeats
---
sequenceDiagram
    autonumber
    actor MEM as Member

    box rgba(128,128,128,0.20) User's browser
        participant WEB as Shogun Web
    end
    box rgba(17,104,189,0.25) Google's cloud, Firebase project
        participant FN as Hub Functions
        participant FS as Hub Database
    end
    box rgba(46,160,67,0.20) Owner's hardware
        participant SRV as Shogun Server
        participant DB as Server Database
    end

    %% ---------- 1. Heartbeats while the Server runs ----------
    Note over SRV: Claimed (Flow A).<br/>Loads the credential<br/>from the data folder
    Note over MEM,WEB: Has the server on screen.<br/>The Firestore listener<br/>from Flow C is open

    loop Every 2 minutes, and right away when the status changes: Scanning, Busy, Warning. Never less than 30 seconds apart
        SRV->>FN: heartbeat(serverId, status, addresses, version)<br/>[HTTPS/JSON · server credential]
        FN->>FS: Read serverSecrets/{serverId} and servers/{serverId}
        FS-->>FN: Credential hash, previous hash during a rotation,<br/>and membershipVersion
        Note over FN: Compares<br/>hash(credential) with<br/>the stored hash,<br/>in constant time

        alt Hub unreachable, or an error from Google's side
            Note over SRV: Logs a warning.<br/>Next try waits twice<br/>as long, up to 15 min.<br/>Keeps serving media
        else Credential refused: revoked by the owner
            FN-->>SRV: 401 unauthenticated
            Note over SRV: Stops heartbeats.<br/>Prints a new claim code:<br/>back to Flow A.<br/>Keeps serving media<br/>with the member list<br/>it already has
        else Credential accepted
            FN->>FS: Update servers/{serverId}: status, addresses, version,<br/>lastHeartbeatAt = Google's clock
            FN-->>SRV: 200, membershipVersion
            FS-)WEB: Listener: server document changed<br/>[Firestore SDK · Firebase login token]
            WEB-->>MEM: Status dot updates

            opt membershipVersion differs from the saved one
                SRV->>FN: members(serverId)<br/>[HTTPS/JSON · server credential]
                FN->>FS: Read servers/{serverId}/members
                FS-->>FN: Members and roles
                FN-->>SRV: Member list and membershipVersion
                SRV->>DB: Add new members with default permissions, update roles,<br/>mark missing members Removed, save membershipVersion
                Note over SRV: Removed members'<br/>streams stop now<br/>(Flow F)
            end
        end
    end

    %% ---------- 2. When heartbeats stop ----------
    Note over SRV: Stops: crash,<br/>power cut, or the<br/>owner's internet<br/>goes down.<br/>Nothing tells the Hub
    Note over WEB: While the server list<br/>is on screen, re-checks<br/>the last heartbeat's age<br/>every minute.<br/>Over 6 minutes old<br/>counts as offline,<br/>whatever the stored<br/>status says
    WEB-->>MEM: "Offline since 9:42 PM"

    loop Every 5 minutes: markStaleServersOffline, a scheduled function
        FN->>FS: Find servers not marked offline whose<br/>lastHeartbeatAt is over 6 minutes old
        FS-->>FN: Stale servers
        FN->>FS: Set status = offline
        FS-)WEB: Listener: status changed to offline<br/>[Firestore SDK · Firebase login token]
    end
    Note over FN,FS: The stored status catches up at most about 11 minutes<br/>after the last heartbeat
```

### What each request carries

The **Arrow** column uses the diagram's numbers.

| Arrow  | Request                 | From -> To                     | Credential               | Why that one                                                                                                                              |
| ------ | ----------------------- | ------------------------------ | ------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------- |
| 1      | heartbeat               | Shogun Server -> Hub Functions | **Server credential**    | Proves the report comes from the claimed Server. Without it, anyone who knows the server ID could mark it online or change its addresses. |
| 9      | members                 | Shogun Server -> Hub Functions | **Server credential**    | The member list is private to the group. Only the Server it belongs to may download it.                                                   |
| 7, 18  | Listener updates        | Hub Database -> Shogun Web     | **Firebase login token** | Sent on the listener Flow C opened. Security Rules already decided which servers this user can see.                                       |
| 15, 17 | markStaleServersOffline | Hub Functions -> Hub Database  | **None from outside**    | Started by Google's scheduler, not by a request, and runs with the function's own Google identity. Nobody outside can call it.            |

### What gets stored, and how

| Value                                       | Where                                              | Raw or hash | How long                                                                              |
| ------------------------------------------- | -------------------------------------------------- | ----------- | ------------------------------------------------------------------------------------- |
| Server credential                           | Server data folder                                 | Raw         | Until it's rotated (every 30 days) or revoked                                         |
| Server credential                           | serverSecrets (Hub Database)                       | Hash        | The current hash, plus the previous one during a rotation's grace period              |
| Status, addresses, version, lastHeartbeatAt | servers/{serverId} (Hub Database)                  | Plain       | Overwritten by every heartbeat                                                        |
| Membership version                          | servers/{serverId}, and a saved copy on the Server | Plain       | Raised by every membership change (Flows E and F)                                     |
| Member list                                 | Server Database                                    | Plain       | Synced copy. Removed members stay as Removed rows, so their watch progress isn't lost |

### Decisions and open questions

- **The Hub's clock, not the Server's.** lastHeartbeatAt is set by Hub Functions from Google's clock. If the Server's clock is wrong, its own timestamps would make it look online or offline when it isn't.
- **Offline is worked out, not reported.** A Server that has crashed can't say so. Shogun Web judges the age of the last heartbeat itself, and the scheduled function only tidies up the stored status. That's why the app shows Offline after 6 minutes even though the stored status can lag by up to 11.
- **The Hub going down never stops the Server.** Passes are checked against the public keys the Server already has, and the member list is local, so a missing Hub only means no status updates and no membership syncs until it's back.
- **Shogun Web re-checks on a timer.** A Firestore listener only fires when the document changes, and a server that has stopped never changes it. So while the server list is on screen, Shogun Web re-checks each server's last heartbeat every minute, and stops when the list is closed (Phase 4 Step 6).
- **The cost check counts reads, not only writes.** Each heartbeat is 1 write and 2 reads (serverSecrets, and the server document for the membership version). Every member with the server list open is also charged 1 read per heartbeat through their listener. Phase 2A Step 7 now counts all of these: a group of 5 servers with 5 members each stays well inside the free quota, and writes run out first, at about 27 servers.
- **Extra heartbeats are capped at one every 30 seconds.** Without a cap, a status flipping back and forth (Busy, not Busy, Busy) could send many heartbeats a minute. Changes during the wait ride along in the next heartbeat, so the Hub still gets the latest status. In the worst case that's 2,880 writes a day for one server, which is why it's 30 seconds and not less (Phase 2A Step 7).
- **Not drawn: credential rotation.** Once a day the Server checks whether its credential is 30 days old and rotates it if so (Phase 2A Step 7B). It's a separate call that shares only the credential with this flow. The grace period it relies on is the "previous hash" in arrow 3.
- **Not a participant: Google's scheduler.** Firebase sets it up for scheduled functions, and it isn't in the container diagram, so it's in the loop's label rather than a column.
