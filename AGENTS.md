# Local Repository Rules (`xone`)

## Git & Pull Request Policy (Local Exception)

This repository is a personal fork (`Locoxella/xone`) of `dlundqvist/xone` maintained exclusively for local consumption (DKMS / Fedora RPM builds).

- **Do NOT open Pull Requests against the fork (`origin/master`) or upstream (`dlundqvist/xone`) for now.** Changes on `feat/xpad-coexistence` are tailored for local use only.
- **Keep `master` as a clean mirror of `upstream/master` (`dlundqvist/xone:master`)** so automated upstream sync can fast-forward it without divergence.
- **Work directly on `feat/xpad-coexistence`**: commit and push changes directly to `feat/xpad-coexistence` (preferring a linear history without merge commits so automated rebases onto `upstream/master` stay clean).
