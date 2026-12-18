# repol: manual recovery (no `repol` script needed)

The `repol` script is convenience only. A `.repol/` vault is plain `age` + `tar`,
so you can recover the tree on any machine with just the `age` binary. This is the
break-glass playbook for when you have the vault but not the script.

## What you need in front of you

A `.repol/` directory with:

- `repo.repol` -- the encrypted snapshot. It is `age( tar(your whole tree) )`,
  encrypted TO the public key (an age `X25519` file). A big vault may instead be
  stored as parts `repo.repol.part000`, `repo.repol.part001`, ... (so no single
  file trips a host's 100 MiB limit). They concatenate back into exactly that one
  `age` stream; see "If the snapshot is split into parts" below.
- `key.age`    -- the private age identity, wrapped under YOUR PASSPHRASE
  (an age `scrypt` file). You decrypt this with the passphrase you set at `init`.
- `pub`        -- the public key. Not secret. Only needed if you want to re-seal.

And `age` installed: `age --version`. On Debian/Ubuntu: `apt install age`.
Static binaries: https://github.com/FiloSottile/age/releases (just `age` + `age-keygen`).

## Recover the tree (the only thing you usually need)

Two steps: unwrap the private key with your passphrase, then use it to decrypt the
snapshot and untar it. Do the key unwrap onto tmpfs so the plaintext key never
hits disk.

```bash
cd /path/to/yourproject          # the dir that CONTAINS .repol/

# 1. unwrap the private key (age prompts for your passphrase once).
#    /dev/shm is RAM-backed so the plaintext key never touches disk.
umask 077
age -d -o /dev/shm/repol.key .repol/key.age

# 2. decrypt the snapshot with that key and extract it OVER the current dir.
#    repo.repol is a tar of the project root (paths like ./.git, ./src, ...).
age -d -i /dev/shm/repol.key .repol/repo.repol | tar -xf - -C .

# 3. shred the plaintext key.
rm -f /dev/shm/repol.key
```

That restores everything that was sealed, INCLUDING the real `.git`, so your normal
repo (with its real remote) comes back too. The snapshot never contains `.repol/`
itself, so your vault is left alone.

### If the snapshot is split into parts

If `.repol/` holds `repo.repol.part000`, `repo.repol.part001`, ... instead of a
single `repo.repol`, just rejoin them before decrypting. The parts are zero-padded,
so a plain `cat` of the glob feeds `age` the bytes in the right order. Everything
else is identical:

```bash
age -d -o /dev/shm/repol.key .repol/key.age
cat .repol/repo.repol.part* | age -d -i /dev/shm/repol.key | tar -xf - -C .
rm -f /dev/shm/repol.key
```

Sanity check before trusting it: `cat .repol/repo.repol.part* | head -c 60` should
start with `age-encryption.org/v1` then `-> X25519`, same header as an unsplit
`repo.repol`. (The `repol` script's `unlock` does this rejoin for you; this is only
for the no-script break-glass case.)

### Restore into an empty dir instead (safer, non-destructive)

If you don't want to splat over an existing tree, extract into a fresh dir and look
before copying:

```bash
mkdir -p ~/restored && \
age -d -o /dev/shm/repol.key .repol/key.age && \
age -d -i /dev/shm/repol.key .repol/repo.repol | tar -xf - -C ~/restored && \
rm -f /dev/shm/repol.key
ls -la ~/restored
```

## Just peek inside without extracting

```bash
age -d -o /dev/shm/repol.key .repol/key.age
age -d -i /dev/shm/repol.key .repol/repo.repol | tar -tf - | less   # list contents
rm -f /dev/shm/repol.key
```

## Recovering from the vault's git history (an OLD snapshot)

The vault has its own local git tracking `repo.repol` over time. To restore a past
version, check that blob out first, then decrypt it the same way:

```bash
cd .repol
git log --oneline                 # find the commit you want
git show <commit>:repo.repol > /tmp/old.repol        # if that commit stored a monolith
# ...or, if that commit stored parts, rejoin them in order:
#   for p in $(git ls-tree --name-only <commit> | grep '^repo.repol.part' | sort); do \
#     git show "<commit>:$p"; done > /tmp/old.repol
cd ..
age -d -o /dev/shm/repol.key .repol/key.age
age -d -i /dev/shm/repol.key /tmp/old.repol | tar -xf - -C ~/restored
rm -f /dev/shm/repol.key /tmp/old.repol
```

## If you ONLY have repo.repol + the raw private key (no key.age / no passphrase)

`key.age` just wraps the same X25519 identity. If you ever stored the unwrapped
identity (`AGE-SECRET-KEY-1...`) somewhere safe, skip the unwrap step:

```bash
printf 'AGE-SECRET-KEY-1....\n' > /dev/shm/repol.key
age -d -i /dev/shm/repol.key repo.repol | tar -xf - -C ~/restored
rm -f /dev/shm/repol.key
```

## What the snapshot does and does NOT contain (.repolignore)

repol IGNORES your `.gitignore` on purpose, so the snapshot carries things git
refuses to: your `secrets/`, and any nested `.git`/`.jj` dirs as plain files.

If a `.repolignore` exists at the project root, `repol seal` honored it (gitignore
syntax, but the ONLY ignore source). For `~/infra` it excludes a live repo's
VOLATILE bookkeeping only (jj `working_copy/`, `op_heads/`, `op_links/`,
`op_store/`, `index/`, and git `index`, `*.lock`, `logs/`, `FETCH_HEAD`...). All
real HISTORY is kept: `.git/objects` + refs, and jj's `store/extra` metadata. jj
backends onto the real `.git` (`.jj/repo/store/git_target` -> `../../../.git`), so
the kept git objects ARE the jj content.

Consequence on restore: you get a complete working tree + full git/jj history. The
excluded bits are all rebuildable (`git reset` reconstructs `.git/index`; jj
rebuilds its op/index state on first use). Nothing you can't regenerate is missing.

## Re-seal by hand (rebuild repo.repol without the script)

Encryption needs only `pub` (no passphrase), same as `repol seal`. NOTE: this
plain command does NOT honor `.repolignore` (it seals the whole tree minus the
vault). That is fine for recovery; it just may include the volatile churn files.
To honor `.repolignore` by hand you'd need the script's find+`git check-ignore`
walk; for a one-off rescue, the whole-tree seal below is simplest and safe:

```bash
tar -cf - --numeric-owner -C /path/to/yourproject \
    --exclude='./.repol' --exclude='./.repol/*' . \
  | age -r "$(cat .repol/pub)" -o .repol/repo.repol
```

Then version it if you want: `git -C .repol add -A && git -C .repol commit -m seal`.

## Sanity facts (so you trust the commands)

- `head -c 60 .repol/key.age`  starts with `age-encryption.org/v1` then `-> scrypt`
  => passphrase-wrapped. `age -d` will prompt for the passphrase.
- `head -c 60 .repol/repo.repol` shows `-> X25519` => encrypted to the pub key,
  needs the private identity (`-i`), no passphrase.
- The decrypted stream is a POSIX tar anchored at `.`; extract with plain `tar -xf -`.

No `repol`, no special tooling. If `age` and `tar` exist, the data is recoverable.
