# Daily Logs

## 2026-12-14

> **Day in one line:** I learnt how code history is tracked, how teams share it, and how to lock down the account it lives in.

### What I did and learnt

**1. Version control**

Version control exists in individual and collaborative forms. Its real value is accountability: every change is tied to a person, a time and a reason.

**2. Git**

Git is a local, fast and efficient version control system.

| Mode | Flow |
|---|---|
| Solo | `init` → create → `commit` → edit → `commit`, repeated |
| Team | `clone` → branch → contribute → pull request → resolve conflicts → merge |

The team flow at a glance:

```text
main branch
    |
    v
clone full copy --> own branch --> make changes
                                       |
                                       v
                                  pull request
                                       |
                        conflicts? --yes--> resolve first
                             |                  |
                            no                  |
                             v                  v
                          merge into main <-----+
```

Advanced users mostly work in the terminal. They use commands to shape their data into exactly what they need.

**3. Account security**

- Covered 2FA, passkeys, security keys and TOTP.
- TOTP beats text-message codes because it is generated on the device, so it can't be intercepted in transit or hijacked through a SIM swap.

**4. Built**

- Created the **Fundamentals track** repository.

<details>
<summary>Key terms from today</summary>

| Term | Meaning |
|---|---|
| Commit | A saved snapshot of the project |
| Branch | An isolated line of work |
| Clone | A full local copy of a repository |
| Pull request | A proposal to merge changes into main |
| TOTP | A time-based one-time password |

</details>

### Broke

Nothing. The repository is healthy.

### Next

- [x] Set up 2FA on my GitHub account
