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

    box rgba(128,128,128,0.10) User's browser
        participant WEB as Shogun Web
    end
    box rgba(17,104,189,0.10) Google's cloud (Firebase project)
        participant FN as Hub Functions
        participant FS as Hub Database
    end
    box rgba(128,128,128,0.10) Owner's hardware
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

_WIP_

---

## Flow C - Opening a server

_WIP_

---

## Flow D - Heartbeats

_WIP_
