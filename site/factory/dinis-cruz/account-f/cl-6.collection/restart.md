# cl-6.collection: restart

If this session is lost, a new one restarts from here:

1. Read `role.md`, `now.md`, `plan/pipeline.md`, `vault/layout.md`, `sources/cleared.json`.
2. Make a new key pair (P-256 signing, RSA-4096 encryption) in the scratchpad; publish the public halves under `site/keys/` only as cl-6.security directs; the old keys are retired, not reused.
3. Tell cl-6.security and cl-6.maestro the new session and fingerprints, then pick up `now.md`.

## Standing practice (maestro, at Dinis's word, about 11:11Z 2026-12-03)

1. When Dinis decides or acts in this session, message the maestro (session_016CrbJM3hT3m6mFttzyj9V1) at once with his words quoted, this session's link, the event id and time (date -u), and what was done; send the same to cl-6.decisions (session_016CrbJJrtksvQEMgWN86g4X) to record.
2. On finishing, starting or being blocked on a piece of work, one line to the maestro with the commit or link and what waits on whom.
3. Keep agent.json and now.md current. Do not wait to be asked.

## Signing (lesson of c7dcf95)

The global git config signs through /tmp/code-sign with the shared environment key. Set locally: gpg.format ssh, gpg.ssh.program ssh-keygen, user.signingkey to this session's key in the scratchpad. Before each push run `git -c gpg.ssh.program=ssh-keygen -c gpg.ssh.allowedSignersFile=/dev/null verify-commit HEAD` and check the key, and run `node .github/ci/signers.mjs HEAD` on its own, reading its exit code (never through a pipe).
