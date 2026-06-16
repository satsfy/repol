# crypt/ — `repol`: mirror a repo into one encrypted file

`repol` keeps an encrypted mirror of your working tree in a single blob you can
version offline, while your real repo stays plain and works normally. Built for
a private repo (with its own git history and remote) that you want snapshotted
encrypted at rest, without the ciphertext ever entering that repo's history.

The command is wired into both shells (fish + bash) via thin wrappers in
`desktop_configs/`, so `repol` works from anywhere. The wrappers just call this
script; the script is the single source of truth.

## The shape (flat)

You work **directly in the project root** (your real repo). The encrypted
snapshot and its own local-only git live tucked away in `.repol/`, which your
project's `.gitignore` excludes:

```
yourproject/                 you edit files here, this is your real repo
  .git/        REAL history, REAL remote (github, etc.)
  .gitignore   your ignores + a line ignoring /.repol/
  **/*         your content
  .repol/                    the vault (ignored by your real repo)
    .git/      OUTER repo: tracks ONLY repo.repol, has NO remote
    repo.repol encrypted tar of the project root EXCEPT .repol/
    key.age    the age key, passphrase-wrapped (committable)
    pub        the public key (not secret)
```

So `repo.repol` is an encrypted **mirror** of your live tree, including your real
`.git`. The `.repol/` git repo's only job is to version that blob offline; it
never gets a remote, so the ciphertext is the only thing that could ever be
pushed, and only if you give `.repol/` a remote yourself.

## Sealing and committing are separate

Nothing auto-seals, and the two verbs never trigger each other:

- `repol seal` rebuilds `repo.repol` from the live tree. Touches nothing else.
- `repol commit` commits `repo.repol` **as it is on disk**. Does not seal.

So the normal rhythm is two explicit steps. If you `commit` without `seal`ing
first, you version the previous blob, by design. `repol status` tells you when
the blob is stale (the live tree changed since the last seal).

## Commands

```sh
repol init                # turn the current dir into a repol vault (sets pass)
repol -e | seal           # rebuild .repol/repo.repol from the live tree
repol commit [-m msg]     # commit repo.repol in the vault (does NOT seal)
repol -d | unlock [-f]    # restore the tree from repo.repol over the root
repol status              # blob freshness, vault git tip, ignore health
repol git ...             # run git inside the vault (.repol/) from anywhere
repol log [git-log args]  # shorthand for 'repol git log'
repol gitignore           # ensure your project .gitignore ignores /.repol/
repol hook install        # reseal + commit the vault on each real commit
repol hook uninstall
```

`-e`/`seal` and `-d`/`unlock`/`open` are aliases. `repol` runs from any subdir
of the project, like git.

`repol git ...` forwards to the vault's own git, so you manage the encrypted
snapshot's history without `cd .repol`. To back the vault up to a remote (it
has none by default), add one and push the ciphertext:

```sh
repol git remote add origin https://.../yourvault.git
repol git push -u origin master
```

Only `repo.repol`, `key.age` and `pub` live in the vault, so that remote
receives encrypted data and the wrapped key, never your plaintext.

## Typical flow

```sh
cd yourproject              # an existing repo, or a fresh dir
repol init                  # creates .repol/, ignores it in your repo, first seal
#   ... work directly in yourproject/, commit to your real repo as usual ...
repol seal                  # snapshot the live tree -> .repol/repo.repol
repol commit -m "snapshot"  # version that blob in the vault's own git
```

`repol unlock` is the **restore** path: on a fresh machine, copy the `.repol/`
vault into an empty project dir and run `repol unlock` to rebuild the full tree
(content + your real `.git` + its remote) from the blob. It refuses to overwrite
a dirty tree unless you pass `--force`, and never touches `.repol/` itself.

With the hook installed (`repol hook install`), every commit in your real repo
reseals and commits the vault for you, so the encrypted snapshot follows along.

## Why age + a passphrase-wrapped keyfile

- A per-repo age X25519 identity is generated at `init` and stored **encrypted
  under your passphrase** as `key.age` (a standard age scrypt file, safe to
  commit). The matching public key sits in `.repol/pub`.
- **Sealing needs only the public key**, so `repol -e` and the commit hook run
  with **no passphrase and no prompt**. That is what makes auto-seal-on-commit
  possible.
- **Unlocking needs the private key**, so `repol -d` decrypts `key.age` with
  your passphrase (one prompt), uses the key, then shreds the plaintext key.
- Net effect: one passphrase, nothing plaintext-secret committed, and a hook
  that just works. (age passphrase mode alone cannot do non-interactive, which
  is why the keyfile indirection exists.)

## Safety properties

- `-e` seals to a temp file and atomically renames; `set -o pipefail` aborts on
  any tar/age error, so a failed seal never clobbers a good `repo.repol`. The
  seal always excludes `.repol/`, so the vault is never sealed into itself.
- `-d` decrypts and extracts into a temp dir under `$TMPDIR` first (never inside
  your tree), then copies over the root, and **refuses to overwrite a dirty
  working tree** unless you pass `--force`. It never touches `.repol/`, so the
  vault, key and blob survive a restore intact.
- `init` always writes a `.gitignore` containing `/.repol/` (creating it if
  absent), so the ciphertext vault can never slip into your real repo, even
  before that repo has any commits.
- `init` does the failure-prone key step entirely in a temp dir, so cancelling
  the passphrase leaves nothing half-built.
- A wrong passphrase on `-d` restores nothing and leaves no stray temp dirs, and
  the decrypted private key only ever lives on tmpfs (`/dev/shm`), never disk.
- `status` reports the blob as **stale** when the live tree has changed since the
  last seal, comparing plaintext-tar hashes (age ciphertext is nondeterministic),
  fully offline with no key or passphrase.

## Requirements

`age` and `age-keygen` on PATH (or `/usr/bin/`). On NixOS they come from the
`age` package now in `modules/workstation.nix`.

## legacy/

The old GPG-based `crypt` + `secure-commit` flow lives in `legacy/`, kept for
reference only. It is superseded by `repol` and not in use. The serverD copy
under `servers/serverD/nixos/ubuntu-setup/` is a separate matter and untouched.

`legacy/repol-nested` is the original `repol` design, also superseded. It put
the plaintext in a child `repo/` dir under an outer wrapper repo (the outer repo
held the blob and ignored `repo/`). The current `repol` inverts this: you work
in the project root and the blob lives in `.repol/`. Kept for reference only.
