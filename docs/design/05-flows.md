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
    Note over SRV: Starts with no credential file.<br/>Makes a registration secret (raw, memory only)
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
        Note over FS: Claim code: hash only<br/>Registration secret: hash only
        FN-->>SRV: 200 claim code "7KQ2M9XD"
    end

    SRV-)OWN: Prints the claim code [console and log]
    Note over SRV: The claim code is the only secret<br/>ever written to the log

    %% ---------- 2. Wait for the owner ----------
    loop Every 5 seconds while the claim is pending
        SRV->>FN: getClaimStatus(serverId, registrationSecret)<br/>[HTTPS/JSON · registration secret]
        FN->>FS: Find the claim by serverId AND hash(registrationSecret)
        FN-->>SRV: state: pending
        opt 30 minutes pass with no claim
            Note over SRV: Code expired. Calls registerServer<br/>again (arrow 1) and prints a new code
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
            Note over FS: serverSecrets: credential hash only<br/>Claim: RAW credential, until collected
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
    Note over SRV: Saves the credential in the data folder<br/>RAW, owner-only file permissions
    SRV->>DB: Add Member(firebaseUid = ownerUid, role Owner)
    Note over SRV: Health endpoint now shows the server ID.<br/>Starts heartbeats (Flow D)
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

    %% Box titles must not contain parentheses: Mermaid reads the color up to the LAST ")" on the line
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
    Note over WEB: Loading screen until the SDK reports<br/>whether a session is saved

    %% ---------- 2. Session or sign-in ----------
    alt Session saved from an earlier visit
        Note over WEB: SDK reads both tokens from IndexedDB
        opt The saved ID token has expired
            WEB->>AUTH: Exchange the refresh token for a new ID token<br/>[HTTPS · refresh token]
            AUTH-->>WEB: New ID token, valid 1 hour
        end
    else No saved session
        WEB-->>ACC: Sign-in page
        Note over ACC,WEB: Sign up, forgot password and email<br/>verification start here. Not drawn
        ACC->>WEB: Email and password
        WEB->>AUTH: signInWithEmailAndPassword<br/>[HTTPS · email and password]
        Note over AUTH: Password: hash only
        alt Wrong email or password
            AUTH-->>WEB: auth/invalid-credential
            WEB-->>ACC: "Email or password is incorrect."
            Note over AUTH,WEB: Same error whether or not the email has an account.<br/>Flow ends here, the user tries again
        else Correct
            AUTH-->>WEB: ID token, valid 1 hour, and refresh token
            Note over WEB: SDK saves both tokens in IndexedDB, RAW
        end
    end

    %% ---------- 3. Signed in ----------
    alt Email not verified, read from the ID token
        WEB-->>ACC: "Check your inbox" page, with a resend button
        Note over WEB: Flow ends here. Hub Functions refuse<br/>unverified users even if the page is skipped
    else Email verified
        WEB->>FS: Read users/{uid}<br/>[Firestore SDK · Firebase login token]
        Note over FS: Security Rules check request.auth<br/>before returning anything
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
            Note over WEB: SDK deletes both tokens from IndexedDB
            WEB-->>ACC: Sign-in page
        end
    end
```

### What each request carries

The **Arrow** column uses the diagram's numbers.

| Arrow | Request                          | From -> To                  | Credential                | Why that one                                                                                          |
| ----- | -------------------------------- | --------------------------- | ------------------------- | ----------------------------------------------------------------------------------------------------- |
| 2     | Get the app's files              | Shogun Web -> Web Hosting   | **None**                  | The app's files are public. Nothing in them is secret.                                                |
| 8     | signInWithEmailAndPassword       | Shogun Web -> Firebase Auth | **Email and password**    | The one moment the user proves who they are. Everything after runs on tokens.                        |
| 4, 16 | Exchange the refresh token       | Shogun Web -> Firebase Auth | **Refresh token**         | Gets a fresh ID token without asking for the password again. Firebase Auth can refuse it if revoked. |
| 13    | Read users/{uid}                 | Shogun Web -> Hub Database  | **Firebase login token**  | Security Rules read the user's ID from it (`request.auth.uid`) to decide what they may see.          |

### What gets stored, and how

| Value         | Where                     | Raw or hash | How long                                                              |
| ------------- | ------------------------- | ----------- | --------------------------------------------------------------------- |
| Password      | Firebase Auth             | Hash        | Until the user changes it. Shogun's own code never stores it.         |
| ID token      | Browser IndexedDB         | Raw         | 1 hour, then replaced                                                 |
| Refresh token | Browser IndexedDB         | Raw         | Until sign-out, or until Firebase Auth revokes it                     |
| Profile       | users/{uid} (Hub Database) | Plain      | For the account's life. No email or private data (Phase 2A Step 3).   |

### Decisions and open questions

- **Signing in is almost all Firebase's code.** Steps 3, 5, 6 and 10 happen inside the Firebase Auth SDK. They're drawn anyway, because those arrows are where the tokens come from and where they can fail.
- **Shogun Server isn't in this flow.** The ID token is meant for Google's cloud only. Sending it to Shogun Server would let a dishonest owner reuse it against the Hub (Phase 4 lists it as a mistake to avoid). Flow C swaps it for a server pass.
- **Tokens in IndexedDB can be read by any script on the page.** A cross-site scripting bug, or a theme that could run code, would let an attacker copy the refresh token and stay signed in as the user. Now tracked in the Hub threat model as **Stolen Session Tokens** on Shogun Web ([threat model](04-threat-model.md)): themes stay data only, a Content-Security-Policy limits scripts, and user text is never rendered as HTML.
- **Hub Functions check for revoked sessions on every call.** Revoking stops the *refresh* token, but an ID token already handed out stays valid until it expires. So every callable function asks the Admin SDK to check for revocation (Phase 2A Step 5). Security Rules can't do that check, so a revoked user can still *read* Firestore for up to an hour. That's accepted: the reads are limited to what the user could already see.
- **The "check your inbox" page refreshes the token.** The ID token records whether the email was verified *when it was issued*. After the user clicks the link, the page reloads the user and gets a new ID token, or it would keep saying "not verified" (Phase 4 Step 5).
- **Sessions survive closing the browser.** The SDK's default local persistence keeps users signed in until they sign out (Phase 4 Step 5).
- **Not drawn: Google sign-in.** It opens a popup to Google's own sign-in page, and Google isn't in the container diagram. After the popup closes, everything from arrow 11 onward is the same.
- **Not drawn: sign up, password reset and email verification.** Each is short and almost all handled by Firebase Auth. A note on the sign-in page marks where they start.

---

## Flow C - Opening a server

_WIP_

---

## Flow D - Heartbeats

_WIP_
