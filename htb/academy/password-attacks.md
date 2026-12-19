# Password Attacks (HTB Academy)

| | |
|---|---|
| Platform | HTB Academy (CPTS path) |
| Module | Password Attacks |
| Date | 2026-12-19 |
| Progress | Sections 1-6 (in progress) |
| Key techniques | Hashing basics, John the Ripper, Hashcat, custom wordlists & rules, cracking protected files |

## Summary

Module notes on cracking passwords across hashes, OS credentials, and protected files. Core workflow is always the same: **get the hash from somewhere, then crack it offline** with a wordlist, rules, or a mask. The hash always comes from a target you have access to (a dump, a captured handshake, `/etc/shadow`, a locked file) — a name or SSID only helps you build smarter guesses, it is never a hash by itself.

> No module answers, flags or lab credentials here, following HTB Academy's rules.

## Core concepts

- **Authentication** = proving identity. Four factors: something you know (password), have (token/phone), are (biometrics), somewhere you are (geo/IP).
- **Hashing** = one-way function (MD5, SHA-1, SHA-256). You can't reverse a hash; cracking = guess, hash the guess, compare.
- **Salting** = random bytes added before hashing so rainbow tables don't work; the salt is stored with the hash, not secret.
- Identify hash by length: MD5 = 32 hex, SHA-1 = 40, SHA-256 = 64. `hashid -j <hash>` (JtR name) or `hashid -m <hash>` (hashcat mode).
- **Password reuse is the whole game** — ~66% reuse across accounts, so one cracked password often unlocks others (credential stuffing).

## John the Ripper

```bash
# single crack - builds guesses from username / real name / home dir (GECOS)
john --single passwd            # best on Linux /etc/passwd + shadow

# wordlist (dictionary) mode
john --wordlist=/usr/share/wordlists/rockyou.txt <hashfile>
john --wordlist=rockyou.txt --rules <hashfile>      # mutate each word

# incremental - markov-based smart brute force, slowest
john --incremental <hashfile>

# force a format when autodetect is ambiguous (e.g. 32-hex could be md5 OR ripemd-128)
john --format=ripemd-128 --wordlist=rockyou.txt <hashfile>

# show cracked results from the .pot file
john <hashfile> --show
```

- `$6$` prefix = sha512crypt (Linux shadow). `$1$` = md5crypt.
- Single crack is scary-effective on real people: it reversed `Sebastian` -> `NAITSABES`-style guesses straight off the GECOS name.

## Hashcat

Every command: `hashcat -a <attack> -m <hashtype> <hash> [extras]`

```bash
# dictionary (-a 0)
hashcat -a 0 -m 0 <md5hash> /usr/share/wordlists/rockyou.txt

# dictionary + rules
hashcat -a 0 -m 0 <hash> rockyou.txt -r /usr/share/hashcat/rules/best64.rule

# mask (-a 3) - brute force a known pattern
hashcat -a 3 -m 0 <hash> '?u?l?l?l?l?d?s'

hashcat -a 0 -m 0 <hash> wordlist --show
```

| `-m` | hash | | mask | charset |
|---|---|---|---|---|
| 0 | MD5 | | `?l` | a-z |
| 100 | SHA1 | | `?u` | A-Z |
| 1000 | NTLM | | `?d` | 0-9 |
| 1400 | SHA256 | | `?s` | symbols |
| 22000 | WPA/WPA2 | | `?a` | l+u+d+s |

- `-m` uses **numbers** (hashcat) vs john's `--format=` **names**.
- Mask example `?u?l?l?l?l?d?s` = Upper + 4 lower + digit + symbol (like `Hello1!`). You build masks from known password policy, length, or patterns seen in already-cracked hashes — rarely blind.

## Custom wordlists & rules (OSINT-targeted)

When a policy forces complexity, rockyou alone fails. Build a targeted list from OSINT (pet, partner, kids, hobby, employer, birth year, city) then mutate it.

```bash
# rule file (custom.rule) - one transform per line
#   c = capitalize first   $X = append char X   sXY = swap X->Y
#   e.g.  c $1 $9 $9 $8 $!   turns  bella -> Bella1998!

# generate the mutated list (don't crack, just print)
hashcat --force base.list -r custom.rule --stdout | sort -u > mutated.list

# crack with it
hashcat -a 0 -m 0 <hash> mutated.list
```

- **CeWL** scrapes a company site into a wordlist: `cewl https://target.com -d 4 -m 6 --lowercase -w out.wordlist` (`-d` depth, `-m` min length).
- `best64.rule` is the go-to first ruleset (64 common human mutations).

## Cracking protected files (2john)

Extract a crackable hash from a locked file, then crack it like any hash.

```bash
locate *2john*                                   # list all extractors

office2john Confidential.xlsx > protected.hash   # xlsx/docx/pptx
john --wordlist=rockyou.txt protected.hash
john protected.hash --show
```

| File | Tool |
|---|---|
| zip / rar | `zip2john` / `rar2john` |
| pdf | `pdf2john` |
| office | `office2john` |
| ssh key | `ssh2john` |
| keepass | `keepass2john` |

- Office 2013+ uses 100,000 iterations (visible as `*100000*` in the hash) — cracking is **slow**, so a clean targeted wordlist matters more than raw brute force.
- Find SSH keys in post-ex by content, not extension: `grep -rnE '^\-{5}BEGIN [A-Z0-9]+ PRIVATE KEY\-{5}$' /* 2>/dev/null`. Test if one is encrypted with `ssh-keygen -yf <key>` (prompts for passphrase if so).

## Gotchas hit along the way

- `echo -n` matters for hashing — without `-n`, echo appends a newline and you hash the wrong bytes. Quote inputs with `#`/`!` so bash doesn't mangle them.
- rockyou ships gzipped: `sudo gunzip /usr/share/wordlists/rockyou.txt.gz` (needed on each fresh box/instance).
- `.gz` wordlists use `gunzip`, NOT a `2john` tool — those are for password-protected files only.
- Pwnbox (HTB cloud) can't reach your home LAN IPs — download module files *inside* pwnbox's own browser, not your host.
- Channel is shared; **BSSID** identifies one AP. Filter captured handshakes by SSID/BSSID so you only work your own target.

## Lessons learned

- The cracking step is the easy part — the real skill is **sourcing the hash** (dump, handshake, shadow, locked file) and **building the right wordlist**.
- OSINT -> wordlist -> rules is how complex-but-human passwords fall; raw brute force is a last resort.
- **Defender view:** enforce long random passphrases / password managers, salt + high-iteration KDFs (bcrypt/argon2), ban password reuse via breached-password checks (HaveIBeenPwned), and MFA so a cracked password alone isn't enough.
