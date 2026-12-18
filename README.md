# Repo Lock

Keep one encrypted copy of a repo you can back up anywhere

> Let Big Tech pay to host your data without reading your code.

You have a private repo. You want a backup that is safe to store anywhere: a
cheap git host, a USB stick, a folder someone else can see. But you do not want
your actual code sitting there in the clear.

`repol` solves that. It keeps an encrypted copy of your whole project in a single
file. You keep working in your repo exactly like always. When you want a backup,
you run two short commands and the encrypted file updates. That file is the only
thing that ever leaves your machine, and it is useless to anyone without your
passphrase.

- Your real repo stays normal.
- The encrypted copy rides along beside it.
- Use simple and safe `age` passphrase encryption at setup.
- It's non intrusive because the encrypted copy lives in a hidden `.repol/` folder like `.git` or `.jj/`.
- Restore on any machine by cloning your encryped repo to `.repol/` folder on an empty dir, type your passphrase, and your entire project comes back, history and all.

## Try it in 60 seconds

```sh
cd yourproject      # any repo, or even a fresh folder
repol init          # pick a passphrase. done.

# work normally, commit to your real repo like always...

repol seal          # update the encrypted copy from your current files
repol commit -m ok  # save that copy in repol's own little history
```

That is the rhythm: **work, `seal`, `commit`.** `seal` re-encrypts your current
files. `commit` saves that snapshot. Two steps, on purpose, so you are always in
control of what gets captured.

## Backing it up somewhere

The encrypted copy has its own private git that starts with no remote, so nothing
can leak by accident. To back it up, point it at any host and push:

```sh
repol push https://.../yourbackup.git   # the first time
repol push                              # every time after
```

`push` seals when your files changed, commits and pushes, in one step.

That host now holds an encrypted file and nothing else. No code, no history in
the clear.

### Big repos just work

Hosts like GitHub reject any single file over 100 MiB. When your encrypted copy
grows past that, `seal` automatically stores it as ~90 MiB parts
(`repo.repol.part000`, `repo.repol.part001`, ...) instead of one oversized file,
so the push goes through. `unlock` rejoins them for you. You do nothing different,
and `repol status` tells you when a copy is stored as parts.

## Getting it back

On a new machine, drop the `.repol/` folder into an empty directory and run:

```sh
repol unlock        # one passphrase prompt, then your whole project is restored
```

Everything comes back: your files, your real `.git`, your remote. repol refuses
to overwrite a project that has unsaved changes unless you pass `--force`, so you
cannot clobber work by accident.

## Without a terminal

`init` and `unlock` ask for the passphrase on the terminal. A script or an agent
has no terminal, so put it in `REPOL_PASSPHRASE` and nothing is asked:

```sh
REPOL_PASSPHRASE='...' repol init
REPOL_PASSPHRASE='...' repol unlock
```

This goes through `age-plugin-batchpass`, which comes with age 1.3 and later. A
vault made this way opens with the prompt too, and the other way around.

## Commands

```sh
repol init                # set up the current dir (asks for a passphrase)
repol seal                # update the encrypted copy from your current files
repol commit [-m msg]     # save the encrypted copy in repol's history
repol push [-m msg] [url] # seal if needed, commit and push the encrypted copy
repol unlock [-f]         # restore your whole project from the encrypted copy
repol status              # is the copy up to date? is everything ignored right?
repol git ...             # run git on the encrypted copy (e.g. to add a remote)
repol log [args]          # shorthand for 'repol git log'
repol hook install        # auto seal + commit every time you commit your repo
repol hook uninstall
```

`seal` is also `-e`. `unlock` is also `-d` or `open`. Like git, `repol` works
from any subfolder of your project.

### Don't want two steps?

```sh
repol hook install
```

Now every commit in your real repo seals and saves the encrypted copy for you.
You go back to a normal one-step workflow and the backup just keeps up.

## How it stays safe (the short version)

- The encrypted copy lives in `.repol/`, which `init` adds to your `.gitignore`
  immediately. So the ciphertext can never slip into your real repo, even before
  your repo has a single commit.
- Encryption uses [age](https://age-encryption.org). At setup repol makes a key
  for this repo and locks it with your passphrase. Only the locked key gets
  saved, never anything readable.
- Sealing only needs the public half of the key, so it never prompts you. That is
  what lets the commit hook run silently. Unlocking needs your passphrase, and
  the unlocked key only ever lives in memory, never on disk.
- Sealing writes to a temp file and swaps it in only if it fully succeeds, so a
  failed seal can never corrupt a good backup. The encrypted copy never includes
  itself.
