# Bash and Linux Ad Hoc Commands for SRE and Linux Admin Engineers: From Basic to Advanced

A practical, in-depth guide to **diagnosing Linux systems with ad hoc commands** and to **planning, writing and explaining Bash scripts** the way a product-based company expects, including in a coding round for a Senior Linux Admin / SRE role. Every code block is followed by a table that explains each command, flag, construct or design choice, so the *why* sticks along with the *what*.

> **Assumptions:** Bash 4.4 or newer (examples tested on Bash 5.3), GNU coreutils, GNU awk and sed (Ubuntu, Debian, RHEL, Rocky, Amazon Linux). On macOS and BSD some flags differ. Commands that change real systems (`systemctl`, `iptables`, `mount`, `kill`, LVM) are shown for reference and were **not** executed. Scripts and text-processing examples marked as runnable were executed and their output checked.
>
> **Two running threads.** Part A builds an **ad hoc command toolkit** around one question: *a server is misbehaving, what do you type, in what order, and what do the numbers mean?* Part B builds one **production-grade script** from a 5-line snippet to a hardened tool with options, logging, locking, cleanup, retries and tests.

---

## Table of Contents

**Part A: Ad hoc commands (the interactive toolkit)**

- [A1. The mental model: processes, files, streams, exit codes](#a1-the-mental-model-processes-files-streams-exit-codes)
- [A2. Files and navigation](#a2-files-and-navigation)
- [A3. Text processing: grep, sed, awk, sort and friends](#a3-text-processing-grep-sed-awk-sort-and-friends)
- [A4. Users, permissions and access](#a4-users-permissions-and-access)
- [A5. Processes, signals, systemd and logs](#a5-processes-signals-systemd-and-logs)
- [A6. Performance and resource troubleshooting](#a6-performance-and-resource-troubleshooting)
- [A7. Networking troubleshooting](#a7-networking-troubleshooting)
- [A8. Storage, packages, scheduling and system configuration](#a8-storage-packages-scheduling-and-system-configuration)
- [A9. Incident triage runbooks](#a9-incident-triage-runbooks)

**Part B: Bash scripting**

- [B1. Plan before you write](#b1-plan-before-you-write)
- [B2. The mental model: how Bash really works](#b2-the-mental-model-how-bash-really-works)
- [B3. Your first scripts and strict mode](#b3-your-first-scripts-and-strict-mode)
- [B4. Variables, parameters, arrays and string operations](#b4-variables-parameters-arrays-and-string-operations)
- [B5. Control flow and functions](#b5-control-flow-and-functions)
- [B6. Input, output and redirection](#b6-input-output-and-redirection)
- [B7. Text processing inside scripts](#b7-text-processing-inside-scripts)
- [B8. The production script template](#b8-the-production-script-template)
- [B9. Real SRE scripts](#b9-real-sre-scripts)
- [B10. Advanced Bash](#b10-advanced-bash)
- [B11. Quality, security, testing and delivery](#b11-quality-security-testing-and-delivery)

**Part C: Interview preparation**

- [C1. Concept questions](#c1-concept-questions)
- [C2. Coding exercises with solutions](#c2-coding-exercises-with-solutions)
- [C3. Gotchas and one-liner challenges](#c3-gotchas-and-one-liner-challenges)
- [C4. Scenario questions](#c4-scenario-questions)
- [C5. Cheatsheet and study plan](#c5-cheatsheet-and-study-plan)

---

# Part A: Ad hoc commands

An **ad hoc command** is one you type interactively to look at, or change, a live system. SRE work is mostly *reading*: forming a hypothesis, checking it with a command, and narrowing down. Learn each tool for **what question it answers**.

## A1. The mental model: processes, files, streams, exit codes

| Concept | Technical explanation |
|---|---|
| **Everything is a file** | Regular files, directories, devices (`/dev/sda`), sockets and pipes are accessed through file descriptors. `/proc` and `/sys` expose kernel state as files, so `cat /proc/meminfo` is a real, scriptable interface. |
| **Process** | A running program with a PID, a parent (PPID), an owner, an environment, open file descriptors and a working directory. Created by `fork()`, then replaced by a new program with `exec()`. |
| **File descriptors** | `0` = stdin, `1` = stdout, `2` = stderr. Every process starts with these three. Redirection and pipes rewire them. |
| **Exit status** | Every command returns a number in `$?`. `0` = success, non-zero = failure. `126` = found but not executable, `127` = command not found, `128+N` = killed by signal N (`137` = SIGKILL, often the OOM killer, `143` = SIGTERM). |
| **Pipes** | `a \| b` connects a's stdout to b's stdin. Both run **concurrently**. Data streams through a small kernel buffer, which is why pipelines handle huge data in constant memory. |
| **Shell expansion** | The shell, not the command, expands globs (`*.log`), variables (`$HOME`), command substitution (`$(...)`) and braces (`{a,b}`) **before** the command runs. |
| **Users and permissions** | Every process runs as a UID. File access is decided by owner, group and other permission bits (and ACLs, capabilities, SELinux/AppArmor on top). |
| **systemd** | PID 1 on modern distributions. It starts services, tracks them in cgroups, restarts them, and collects their logs in the journal. |
| **Kernel vs user space** | System calls (`read`, `write`, `open`, `connect`) cross into the kernel. `strace` shows them, which is why it is the universal "what is this program actually doing" tool. |

### Getting help offline (a coding-round survival skill)

```bash
man 5 crontab           # section 5 = file formats; section 1 = commands; 8 = admin commands
man -k "disk usage"     # search page descriptions (same as apropos)
help cd                 # documentation for a shell BUILTIN (man has no page for most builtins)
ls --help | less
type -a ls              # how the shell resolves a name: alias, function, builtin or file
command -v rsync        # portable "is it installed, and where?" (use in scripts instead of which)
info coreutils          # long-form GNU manuals
```

| Command | Technical explanation |
|---|---|
| `man N name` | Manual section. `man 7 signal`, `man 2 open` (system calls), `man 5 fstab` are the useful non-default ones. |
| `type -a` | Shows **every** match in resolution order. Explains "why did my script run the wrong `ls`" (an alias or function shadowing the binary). |
| `command -v` | Prints the path or name and returns non-zero if absent. It is the POSIX way to test for a tool, and works with builtins and functions. |
| `help` | Bash builtins (`cd`, `read`, `trap`, `declare`) are documented here, or in `man bash`. |

---

## A2. Files and navigation

```bash
ls -lah                              # long, all files, human sizes
ls -lt | head                        # newest first
ls -ld /var/log /var/log/*           # -d: show the directory itself, not its contents
stat /etc/passwd                     # size, inode, permissions, owner, and all three timestamps
file /bin/ls                         # detect type from content, not from the name
readlink -f /usr/bin/python3         # resolve symlinks to the real path
realpath ./relative/../path          # canonical absolute path
tree -L 2 /etc/nginx                 # directory tree, 2 levels (install `tree` if absent)

cp -a src/ dst/                      # -a archive: recursive + preserve mode, ownership, times, symlinks
cp --reflink=auto big.img copy.img   # instant copy-on-write on btrfs/xfs, normal copy elsewhere
mv -n old new                        # -n: never overwrite
ln -s /opt/app/releases/1.4.2 /opt/app/current    # symbolic link (relative to where it lives)
mkdir -p /srv/app/{logs,tmp,data}    # create parents; brace expansion makes three directories
touch -d '2025-01-01 10:00' marker   # set a specific timestamp
truncate -s 0 /var/log/app.log       # empty a file IN PLACE (keeps the inode and open handles)
install -D -m 0640 -o app -g app conf.yml /etc/app/conf.yml   # copy + set mode/owner + create dirs, in one step
```

| Command | Technical explanation |
|---|---|
| `ls -ld` | Without `-d`, `ls dir` lists the directory's contents. With it, you see the directory's own permissions, which is what you want when debugging "permission denied". |
| `stat` | Shows three times: **atime** (read), **mtime** (content changed), **ctime** (metadata or content changed, cannot be set by users). `ctime` is useful in forensics. |
| `readlink -f` | Follows the whole symlink chain. Release layouts (`current -> releases/1.4.2`) rely on symlinks, so know how to resolve them. |
| `cp -a` | The right default for copying trees: keeps permissions and symlinks. Plain `cp -r` loses ownership and follows some links. |
| `ln -s target link` | The **target string is stored verbatim** and resolved relative to the link's directory. A relative target typed from the wrong directory gives a dangling link. |
| `truncate -s 0` | Empties a log while the writing process keeps its file descriptor. `rm` would remove the name but the process keeps writing to the deleted inode, and the space is **not freed** (see `lsof +L1`). |
| `install` | A single atomic-ish step for deploying files with correct mode and owner. Safer than `cp` followed by `chmod` (which leaves a window with wrong permissions). |

### `find`: the most important file-hunting tool

```bash
find /var/log -type f -name '*.log' -mtime +14                  # older than 14 days
find /var/log -type f -size +100M -exec ls -lh {} +             # bigger than 100 MiB
find / -xdev -type f -size +500M 2>/dev/null                    # -xdev: stay on this filesystem
find /srv -type f -perm -4000                                   # setuid files (security audit)
find /home -type f -perm -o+w                                   # world-writable files
find /etc -type f -newer /etc/passwd                            # modified after another file
find . -type f -name '*.tmp' -delete                            # built-in delete (no exec needed)
find . -name '*.py' -print0 | xargs -0 grep -l 'TODO'           # NUL-separated: safe for odd file names
find . -type f -mmin -10                                        # modified in the last 10 minutes
find /data -user olduser -exec chown newuser {} +               # fix ownership in batches
find . -maxdepth 2 -type d -empty                               # empty directories, at most 2 levels deep
```

| Part | Technical explanation |
|---|---|
| Tests | `-name` (glob, case-sensitive; `-iname` ignores case), `-type f/d/l`, `-size +100M` (the `+` means "greater than"), `-mtime +14` (more than 14 **days**, rounded down, so `+14` means 15 or more), `-perm -4000` (these bits are all set), `-user`, `-newer`. |
| `-exec cmd {} \;` vs `{} +` | `\;` runs the command **once per file** (slow, many forks). `+` passes **many files per invocation**, like `xargs`. Prefer `+`. |
| `-print0 \| xargs -0` | File names may contain spaces and newlines. NUL (`\0`) cannot appear in a name, so it is the only truly safe separator. **Never** parse `ls` or newline-separated `find` output for file names. |
| `-xdev` | Stops at filesystem boundaries. Without it, `find /` also crawls `/proc`, network mounts and other disks. |
| `-delete` | Works as a final action. Put `-delete` **last**, and run the same command with `-print` first to review. |
| Order matters | `find` evaluates left to right. `-name '*.log' -o -name '*.gz' -delete` has surprising precedence. Group with `\( ... \)`. |
| `2>/dev/null` | Hides "Permission denied" noise. Do not use it blindly in scripts, where you want errors. |

### Disk usage: who is eating the space?

```bash
df -hT                                  # per-filesystem usage and type
df -i                                   # INODE usage (a full disk can be full of inodes, not bytes)
du -xsh /var/* 2>/dev/null | sort -h | tail -5         # biggest top-level directories
du -ah /var/log | sort -rh | head -10                   # biggest files and directories, human-sorted
lsof +L1                                                # open files with link count 0: deleted but still held
ncdu /var                                               # interactive disk usage browser (install ncdu)
lsblk -f                                                # block devices, filesystems, mount points
```

| Command | Technical explanation |
|---|---|
| `df -h` | Filesystem-level view (from the superblock). Includes reserved blocks (ext4 reserves 5 percent for root by default). |
| `df -i` | Millions of tiny files (session files, mail queues, build caches) exhaust **inodes** while `df -h` still shows free space. Symptom: "No space left on device" with space available. |
| `du` vs `df` mismatch | `df` is larger than `du` when deleted files are still open (`lsof +L1`), or when other mounts hide data under a mount point. Restart or truncate the holder to reclaim. |
| `sort -h` | Sorts human-readable sizes (`2K`, `4M`, `1G`) correctly. Plain `sort -n` would put `900K` after `2G`. |
| `du -x` | Do not cross filesystem boundaries, so you measure just this mount. |

### Archives, compression and transfer

```bash
tar -czf backup-$(date +%F).tar.gz -C /srv app/        # create gzip tarball (-C: change directory first)
tar -tzf backup.tar.gz | head                          # LIST contents without extracting
tar -xzf backup.tar.gz -C /restore --strip-components=1   # extract, dropping the top directory
tar --exclude='*.log' -czf code.tgz project/           # exclude patterns
gzip -k big.log                                        # compress, keep the original
zcat app.log.gz | grep ERROR                           # search compressed logs without unpacking
zgrep -c ' 500 ' access.log.*.gz                       # count matches across rotated, compressed logs
sha256sum file > file.sha256; sha256sum -c file.sha256 # create and verify a checksum

rsync -aHAX --info=progress2 /srv/app/ backup:/srv/app/       # archive sync over ssh; trailing slash matters
rsync -a --delete --dry-run /src/ /dst/                        # PREVIEW what would be deleted
scp -p file host:/tmp/                                         # simple copy over ssh
```

| Command | Technical explanation |
|---|---|
| `tar -czf / -xzf / -tzf` | `c` create, `x` extract, `t` list, `z` gzip, `f` file. Use `-C dir` to avoid absolute paths in archives. Always list (`-t`) an untrusted archive before extracting it (path traversal). |
| `rsync` trailing slash | `src/` means "the **contents** of src". `src` means "the directory src itself". The difference creates `dst/src/` or not. The most common rsync mistake. |
| `rsync -a` | Archive: recursion plus permissions, times, symlinks, owner and group. `-H` hard links, `-A` ACLs, `-X` extended attributes. |
| `--delete` with `--dry-run` | `--delete` makes the destination an exact mirror, which can delete data. Preview first. |
| `sha256sum -c` | Verifies integrity after a transfer or restore. Backups you never verified are not backups. |

---

## A3. Text processing: grep, sed, awk, sort and friends

Linux admin work is **pipelines over text**: logs, config files and command output. The tools below are the vocabulary.

### Viewing

```bash
less +F /var/log/syslog        # follow mode (Ctrl-C to stop following, then scroll; F resumes)
tail -n 100 app.log            # last 100 lines
tail -F app.log                # follow BY NAME: survives log rotation (-f follows the old inode)
head -n 20 file                # first 20 lines
tail -n +2 data.csv            # everything FROM line 2 (skip a header)
cat -A file                    # show hidden characters: $ = end of line, ^I = tab, ^M = CR (Windows endings)
wc -l file                     # count lines
```

### grep

```bash
grep -rn 'timeout' /etc/nginx/                 # recursive, with line numbers
grep -E 'ERROR|FATAL' app.log                  # extended regex (alternation)
grep -iw 'error' app.log                       # case-insensitive, whole word
grep -v '^#' conf | grep -v '^$'               # strip comments and blank lines
grep -C 3 'OutOfMemory' app.log                # 3 lines of CONTEXT around each match
grep -c ' 500 ' access.log                     # count matching lines
grep -o 'user=[a-z]*' auth.log                 # print ONLY the matching part
grep -l 'password' /etc/*.conf                 # list file names only
grep -rIl --include='*.py' 'import boto3' .    # restrict to file types, skip binaries
grep -P '\d{3}-\d{4}' file                     # Perl regex (lookaheads, \d); GNU grep only
grep -q 'ready' status.txt && echo up          # -q: silent, just set the exit status
```

| Flag | Technical explanation |
|---|---|
| Exit status | `0` = at least one match, `1` = no match, `2` = error. Scripts use `grep -q` in conditions. Note `1` is not an error, which matters under `set -e` (see B3). |
| `-E` | Extended regex: `+ ? \| ( ) { }` work without backslashes. Use it by default. Basic regex needs `\+`, `\|`. |
| `-F` | **Fixed string**, no regex. Faster and safe for text with dots or brackets (an IP address `10.0.0.1` as a regex matches `10x0y0z1`). |
| `-o`, `-w`, `-i`, `-v`, `-c`, `-l`, `-n` | Only-match, whole word, ignore case, invert, count, file names, line numbers. |
| `-r` vs `-R` | `-r` does not follow symlinks (except on the command line), `-R` follows all. |
| `-P` | PCRE: look-ahead and `\d`. Not available in every build, so avoid it in portable scripts. |

### cut, tr, sort, uniq, join, paste, diff

```bash
cut -d: -f1,7 /etc/passwd                      # fields 1 and 7, ':' delimited
cut -c1-10 file                                # characters 1 to 10
tr 'a-z' 'A-Z' < file                          # translate characters (stdin only; takes no file argument)
tr -d '\r' < dos.txt > unix.txt                # delete carriage returns
tr -s ' ' < file                               # squeeze repeated spaces into one
sort -k2,2 -n file                             # sort numerically on field 2 only
sort -t, -k3,3nr data.csv                      # comma-separated, field 3, numeric, reverse
sort -u file                                   # unique lines (sort + uniq)
sort file | uniq -c | sort -rn | head          # the frequency-count idiom
uniq -d file                                   # show only duplicated lines (input must be sorted)
comm -12 <(sort a) <(sort b)                   # lines common to both sorted inputs
comm -23 <(sort a) <(sort b)                   # lines only in a
diff -u old.conf new.conf                      # unified diff (what code review shows)
diff -rq dirA dirB                             # which files differ between two trees
paste -sd, file                                # join all lines with commas
column -t -s, data.csv                         # align CSV as a table for reading
```

| Command | Technical explanation |
|---|---|
| `sort \| uniq -c \| sort -rn` | **The** frequency idiom: sort so equal lines are adjacent, count runs, sort counts descending. `uniq` only collapses **adjacent** duplicates, which is why the first sort is required. |
| `sort -k2,2` | `-k2` means "from field 2 to end of line". `-k2,2` limits the key to field 2 alone. A very common mistake. |
| `sort` locale | Sorting depends on `LC_ALL`. For speed and byte-order determinism in scripts use `LC_ALL=C sort`. |
| `comm` | Set operations on two **sorted** files (column 1 only-in-A, 2 only-in-B, 3 both). `-12` keeps just column 3: the intersection. |
| `<(cmd)` | **Process substitution**: the command's output appears as a file name (`/dev/fd/63`). It lets tools that need file arguments read pipelines. |
| `tr` | Operates on **characters**, reads only stdin. For multi-character replacement use `sed`. |

### sed

```bash
sed -n '10,20p' file                           # print only lines 10 to 20
sed 's/foo/bar/g' file                         # substitute globally (print result)
sed -i.bak 's/^PermitRootLogin.*/PermitRootLogin no/' /etc/ssh/sshd_config   # in-place edit, keep a .bak
sed '/^#/d;/^$/d' file                         # delete comment and blank lines
sed -n '/ERROR/{p;n;p}' app.log                # print matching line and the next one
sed 's/\(.*\)@\(.*\)/\2: \1/' emails           # capture groups: swap user@domain
sed -E 's/([0-9]+)\.([0-9]+)/\2.\1/' file      # extended regex: no backslashes on groups
sed '1i # managed by ops' file                 # insert a line before line 1
sed -n '$=' file                               # count lines (print line number of the last line)
```

| Part | Technical explanation |
|---|---|
| `s/pattern/replacement/flags` | The core command. Flags: `g` all matches per line, `I` ignore case, `p` print, a number for the Nth match. Any delimiter works (`s\|/usr/bin\|/opt/bin\|`), which avoids escaping slashes in paths. |
| `-n` with `p` | Suppresses automatic printing, so only explicitly printed lines appear. |
| `-i.bak` | In-place editing with a backup. **Always keep a backup or work in version control** for system files. `-i` without a suffix is irreversible. (BSD/macOS `sed` requires an argument after `-i`.) |
| Addresses | A line number, a range `10,20`, a regex `/ERROR/`, `$` (last line). Commands apply only to addressed lines. |
| `&` in replacement | Stands for the whole match: `s/[0-9]*/<&>/`. |
| Not for structured data | Do not edit YAML, JSON or XML with regexes. Use `yq`, `jq` or a real parser. |

### awk: the field-oriented language

```bash
awk '{print $1, $NF}' file                     # first and last field of each line
awk -F: '$3 >= 1000 {print $1}' /etc/passwd    # human users (UID >= 1000), ':' separator
awk 'NR==1 || /ERROR/' app.log                 # header line plus every ERROR line
awk '{sum += $3} END {print sum}' file         # total a column
awk '{c[$1]++} END {for (k in c) print k, c[k]}' file     # count by key: associative array
awk 'length > 120' file                        # lines longer than 120 characters
awk '!seen[$0]++' file                         # de-duplicate WITHOUT sorting, keeping first occurrences
awk -v OFS=, '{$1=$1; print}' file             # re-join fields with a comma
awk 'BEGIN{FS=","} NR>1 {sum+=$3; n++} END{printf "avg=%.2f\n", sum/n}' data.csv
```

| Concept | Technical explanation |
|---|---|
| Model | For each input line: split into fields (`$1`...`$NF`), then run every `pattern { action }` whose pattern matches. `BEGIN` runs before input, `END` after. |
| Variables | `NR` (line number overall), `FNR` (per file), `NF` (field count), `FS`/`OFS` (input/output separator), `$0` whole line. |
| Associative arrays | `c[$1]++` auto-creates entries initialised to 0. The workhorse for group-by, counting and joins. Iteration order is **unspecified**, so pipe to `sort`. |
| `!seen[$0]++` | The post-increment returns the old value (0 the first time, so `!0` is true and the line prints). A famous idiom for order-preserving de-duplication. |
| Pattern without action | Default action is `print`. `awk 'NR==1 \|\| /ERROR/'` prints matching lines. |
| `-v var=value` | Pass shell values into awk safely. Never splice shell variables inside the awk program text (quoting and injection problems). |
| Numeric vs string | `$3 >= 1000` compares numerically only if the field looks numeric. Force it with `$3+0`. |

### xargs, tee, and friends

```bash
printf '%s\n' web1 web2 web3 | xargs -I{} -P3 ssh {} 'uptime'   # run ssh in parallel, 3 at a time
find . -name '*.log' -print0 | xargs -0 -n50 gzip               # batches of 50 files
echo "data" | sudo tee /etc/app.conf > /dev/null                # write to a root-owned file from a pipeline
command | tee out.txt | less                                    # save AND view
yes | head -3                                                   # generate repeated lines
seq 1 5 | paste -sd+ | bc                                       # 15: sum with bc
watch -n2 'ss -s'                                               # re-run a command every 2 seconds
timeout 5 curl -s example.com                                   # kill the command after 5 seconds
```

| Command | Technical explanation |
|---|---|
| `xargs` | Builds command lines from stdin. `-I{}` runs once per item with a placeholder, `-n N` N items per run, `-P N` N parallel runs, `-0` for NUL-separated input. Parallel `xargs` is the simplest fan-out tool. |
| `sudo tee` | `sudo echo x > /etc/file` **fails**, because the *redirection* is performed by your unprivileged shell, not by sudo. `echo x \| sudo tee /etc/file` works because `tee` runs as root. Classic interview question. |
| `timeout` | Always wrap commands that can hang (network calls) when scripting. Exit status 124 means the timeout fired. |

### Runnable demo: analysing an access log

```bash
# RUN
set -euo pipefail
cd "$(mktemp -d)"
cat > access.log <<'EOF'
10.0.0.1 - - [10/Oct/2025:13:55:36 +0000] "GET /a HTTP/1.1" 200 2326 0.010
10.0.0.2 - - [10/Oct/2025:13:55:37 +0000] "GET /b HTTP/1.1" 200 120 0.020
10.0.0.1 - - [10/Oct/2025:13:55:38 +0000] "POST /api HTTP/1.1" 500 80 1.500
10.0.0.3 - - [10/Oct/2025:13:55:39 +0000] "GET /missing HTTP/1.1" 404 10 0.005
10.0.0.1 - - [10/Oct/2025:13:55:40 +0000] "GET /a HTTP/1.1" 200 2326 0.015
10.0.0.2 - - [10/Oct/2025:13:56:01 +0000] "POST /api HTTP/1.1" 503 80 2.250
10.0.0.1 - - [10/Oct/2025:13:56:02 +0000] "GET /c HTTP/1.1" 200 900 0.012
10.0.0.4 - - [10/Oct/2025:13:56:03 +0000] "GET /b HTTP/1.1" 200 120 0.030
10.0.0.2 - - [10/Oct/2025:13:56:04 +0000] "GET /a HTTP/1.1" 200 2326 0.018
10.0.0.1 - - [10/Oct/2025:13:56:05 +0000] "POST /api HTTP/1.1" 502 80 0.900
EOF

top_ip=$(awk '{print $1}' access.log | sort | uniq -c | sort -rn | head -1 | awk '{print $2":"$1}')
statuses=$(awk '{c[$9]++} END {for (s in c) print s"="c[s]}' access.log | sort | paste -sd' ')
err_rate=$(awk '$9 >= 500 {e++} END {printf "%.1f", 100 * e / NR}' access.log)
slowest=$(sort -k11,11nr access.log | head -2 | awk '{print $11" "$7}' | paste -sd';')
per_minute=$(awk '{print substr($4, 2, 17)}' access.log | sort | uniq -c | awk '{print $2"="$1}' | paste -sd' ')

echo "top ip:     $top_ip"
echo "statuses:   $statuses"
echo "5xx rate:   ${err_rate}%"
echo "slowest:    $slowest"
echo "per minute: $per_minute"

[[ $top_ip == "10.0.0.1:5" ]]
[[ $statuses == "200=6 404=1 500=1 502=1 503=1" ]]
[[ $err_rate == "30.0" ]]
[[ $slowest == "2.250 /api;1.500 /api" ]]
[[ $per_minute == "10/Oct/2025:13:55=5 10/Oct/2025:13:56=5" ]]
echo "analysis ok"
```

| Part | Technical explanation |
|---|---|
| `<<'EOF'` (quoted) | A here-document with **no expansion**: `$`, backticks and backslashes are literal. Use it for embedded data and config templates. |
| Field positions | In the combined log format `$1` is the client, `$4` the timestamp (starting with `[`), `$7` the path, `$9` the status, `$10` the bytes, and here `$11` is the request time. Always `head -1` the log and count fields before trusting a one-liner. |
| `sort \| uniq -c \| sort -rn \| head -1` | Top talker. Then a second `awk` reformats `count ip` as `ip:count` for easy comparison. |
| `awk '{c[$9]++} END {...}'` | Group-by in one pass, O(lines) memory in the number of **distinct** keys. |
| `$9 >= 500` | Matches every 5xx. `NR` in `END` is the total line count, so the rate needs no second pass. |
| `sort -k11,11nr` | Sort by field 11 only, numerically, descending. Slowest requests first. |
| `substr($4, 2, 17)` | Cuts the minute bucket out of `[10/Oct/2025:13:55:36`. Grouping by minute is the basis of a request-rate-per-minute view. |
| `[[ ... ]]` assertions | With `set -e`, a failing test ends the script with a non-zero status. A cheap, dependency-free self-test. |
| `mktemp -d` | A private temporary directory. Never hard-code `/tmp/x`. |

---

## A4. Users, permissions and access

```bash
id                                   # uid, gid and all groups of the current user
id -nG alice                         # group names of another user
who; w; last -n 10; lastb | head     # who is logged in, what they run, past logins, FAILED logins
getent passwd alice                  # look up a user in ALL sources (files, LDAP, SSSD), not just /etc/passwd
sudo -l                              # what may I run with sudo?
sudo -u appuser -H bash              # a shell as another user, with their HOME

sudo useradd -m -s /bin/bash -G sudo alice          # create user with home, shell and group (Debian: sudo; RHEL: wheel)
sudo usermod -aG docker alice                       # -a is ESSENTIAL: append, do not replace the group list
sudo passwd -l alice                                # lock the password (key login still works)
sudo chage -l alice; sudo chage -M 90 alice         # show / set password aging
sudo userdel -r olduser                             # delete the user and home directory
sudo visudo -f /etc/sudoers.d/ops                   # edit sudoers SAFELY (syntax-checked before saving)
```

| Command | Technical explanation |
|---|---|
| `usermod -G` vs `-aG` | `-G` **replaces** all supplementary groups, which can lock an admin out of `sudo`. `-aG` appends. Group changes apply to **new** logins, not existing sessions. |
| `getent` | Uses NSS, so it sees directory users that `grep /etc/passwd` misses. |
| `visudo` | Locks the file, validates syntax, and refuses to save a broken sudoers file. A syntax error in `/etc/sudoers` can lock out all sudo access. Put custom rules in `/etc/sudoers.d/`. |
| `lastb` | Failed login attempts (needs root). A burst from one IP indicates brute force. |
| `passwd -l` vs `usermod -s /sbin/nologin` | Locking the password does not stop SSH key authentication. Disable the shell or the account (`usermod -e 1`) to block it fully. |

### Permissions

```bash
chmod 640 file                      # octal: owner rw-, group r--, others ---
chmod u+x,go-w script.sh            # symbolic: add execute for owner, remove write for group and others
chmod -R u=rwX,g=rX,o= /srv/app     # capital X: execute only on directories and files already executable
chmod 2775 /srv/shared              # setgid directory: new files inherit the directory's group
chmod +t /tmp                       # sticky bit: only the owner can delete their files
chown -R app:app /srv/app           # owner and group
chown --reference=ref.conf new.conf # copy ownership from another file
umask                               # default permission mask (022 -> files 644, dirs 755)

getfacl /srv/data; setfacl -m u:bob:rx /srv/data       # POSIX ACL: extra user without changing groups
lsattr file; sudo chattr +i file                       # immutable flag: even root cannot modify or delete
stat -c '%a %U:%G %n' /etc/shadow                      # octal mode, owner:group, name
namei -l /srv/app/conf/a.yml                           # permissions of EVERY path component
```

| Concept | Technical explanation |
|---|---|
| Octal bits | `r=4 w=2 x=1`. `640` = owner 4+2, group 4, others 0. For directories: `r` lists names, `w` creates or deletes entries, `x` lets you **enter** and access by name. |
| Special bits | `setuid` (4xxx) runs a program as its **owner**, `setgid` (2xxx) as its group (on directories: group inheritance), `sticky` (1xxx) restricts deletion in shared directories like `/tmp`. |
| `umask 022` | Subtracts bits from the default (666 for files, 777 for directories). Services and cron jobs often run with a different umask than your shell, a classic "works by hand, fails in cron" cause. |
| `namei -l` | "Permission denied" is often a **parent directory** without `x`. `namei -l` shows every component, so you see which one blocks. |
| `chmod -R 777` | Never an acceptable fix. Find the real owner or group problem. |
| Capabilities | `getcap -r / 2>/dev/null` lists binaries with file capabilities (for example `cap_net_bind_service` lets a non-root program bind port 80). Finer than setuid. |

### SSH essentials

```bash
ssh-keygen -t ed25519 -C "alice@laptop"                  # modern key type
ssh-copy-id -i ~/.ssh/id_ed25519.pub alice@host          # install the public key
ssh -J bastion alice@internal                            # jump host
ssh -L 8080:localhost:80 alice@host                      # local port forward: your 8080 -> host's 80
ssh -o BatchMode=yes -o ConnectTimeout=5 host true       # non-interactive, fail fast (use in scripts)
chmod 700 ~/.ssh; chmod 600 ~/.ssh/authorized_keys ~/.ssh/id_ed25519   # permissions sshd REQUIRES
sudo sshd -t && sudo systemctl reload sshd               # validate config BEFORE reloading
```

| Part | Technical explanation |
|---|---|
| Key permissions | `sshd` ignores `authorized_keys` if the file, `~/.ssh` or the home directory is writable by others. "Key login suddenly stopped" is usually permissions. |
| `BatchMode`, `ConnectTimeout` | In scripts, an SSH password prompt or a hang would stall the whole run. These make failures fast and explicit. |
| `sshd -t` | Syntax-checks the config. Reload (not restart) so existing sessions survive. Keep a second session open while changing SSH settings. |
| Hardening | `PermitRootLogin no`, `PasswordAuthentication no`, `AllowUsers` or groups, and fail2ban or equivalent rate limiting. |

---

## A5. Processes, signals, systemd and logs

```bash
ps aux --sort=-%mem | head                 # top memory consumers
ps -eo pid,ppid,user,stat,%cpu,%mem,etime,cmd --sort=-%cpu | head
ps -fp 1234                                # one process, full format
ps -ef --forest | grep -A3 nginx           # process tree
pgrep -af 'java.*myapp'                    # find PIDs by command line (-a shows the command)
pkill -TERM -f 'worker.py'                 # signal by pattern (-f: match the full command line)
pstree -p 1234                             # a process and its children
top -o %MEM                                # interactive; press 1 (per-CPU), c (full command), M/P (sort)
renice +10 -p 1234; nice -n 10 cmd         # lower the scheduling priority
```

| Command | Technical explanation |
|---|---|
| `ps` STAT column | `R` running, `S` sleeping (interruptible), **`D` uninterruptible sleep** (usually waiting on disk or NFS; cannot be killed, and counts toward load average), **`Z` zombie** (finished, parent has not collected the exit status), `T` stopped. |
| `etime` | Elapsed time since start. Reveals a worker that restarted a minute ago, which `CPU%` alone would not. |
| `pgrep`/`pkill` | Match by pattern, not by guessing PIDs. Always run `pgrep -af` first to see what `pkill` would hit. `-f` matches the full command line and can match your own shell command, so be specific. |
| `ps aux \| grep x` | The grep matches **itself**. Use `pgrep`, or `grep '[x]yz'`. |

### Signals

| Signal | Number | Meaning and typical use |
|---|---|---|
| `SIGTERM` | 15 | **Polite termination**, can be caught for graceful shutdown. Default for `kill`. Kubernetes and systemd send it first. |
| `SIGKILL` | 9 | Immediate termination by the kernel. **Cannot be caught.** No cleanup runs (temp files, locks, flushing). Last resort. |
| `SIGHUP` | 1 | Terminal hung up. Daemons conventionally use it to **reload configuration** (`nginx -s reload` sends it). |
| `SIGINT` | 2 | Ctrl-C. |
| `SIGQUIT` | 3 | Ctrl-\, quit with a core dump (Java prints a thread dump). |
| `SIGSTOP` / `SIGCONT` | 19 / 18 | Pause and resume a process (`SIGSTOP` cannot be caught). Ctrl-Z sends `SIGTSTP`. |
| `SIGUSR1` / `SIGUSR2` | 10 / 12 | Application-defined (log reopen, dump stats). |
| `SIGPIPE` | 13 | Writing to a closed pipe (`yes \| head -1` ends `yes` this way). Exit status 141. |

```bash
kill 1234                      # SIGTERM first
kill -0 1234 && echo alive     # signal 0 sends nothing: tests that the process exists and you may signal it
kill -HUP $(cat /run/nginx.pid)
kill -9 1234                   # only after SIGTERM failed and you accept no cleanup
nohup ./long.sh > out.log 2>&1 &    # survive terminal close; & runs in the background
disown -h %1                       # detach an already running job from the shell
jobs; fg %1; bg %1                 # job control
```

| Part | Technical explanation |
|---|---|
| Order of escalation | `SIGTERM`, wait, then `SIGKILL`. A process in state `D` ignores even `SIGKILL` until its I/O returns. |
| `kill -0` | A safe liveness probe, used in PID-file checks. |
| `nohup` / `disown` | Prevent `SIGHUP` on logout. For anything serious, use `systemd` (service or `systemd-run`), `tmux`/`screen`, or a job scheduler, not `nohup`. |

### systemd and journald

```bash
systemctl status nginx                          # state, recent logs, PID, cgroup, last exit code
systemctl is-active nginx; systemctl is-enabled nginx
systemctl list-units --failed                   # what is broken on this host right now
systemctl cat nginx                             # the unit file PLUS drop-ins, as systemd sees it
sudo systemctl edit nginx                       # create an override drop-in (never edit /usr/lib/systemd files)
sudo systemctl daemon-reload                    # after changing unit files
sudo systemctl restart nginx; sudo systemctl reload nginx
sudo systemctl enable --now nginx               # start now and at boot
systemctl list-timers                           # scheduled timer units
systemd-analyze blame | head                    # what slowed the boot
systemd-analyze security nginx                  # sandboxing score of a service

journalctl -u nginx -n 100 --no-pager           # last 100 lines for a unit
journalctl -u nginx -f                          # follow
journalctl -u nginx --since "10 min ago" -p err # errors only, recent
journalctl -b -1 -p warning                     # previous boot, warnings and worse
journalctl _PID=1234                            # by PID; also _COMM=, _SYSTEMD_UNIT=
journalctl --disk-usage; sudo journalctl --vacuum-size=500M
journalctl -k                                   # kernel messages (like dmesg)
```

| Part | Technical explanation |
|---|---|
| `status` | Shows `Active:`, the main PID, the **exit code or signal** of the last run (`status=137/KILL` suggests OOM), and the last log lines. The first command for any service problem. |
| `systemctl cat` / `edit` | Overrides live in `/etc/systemd/system/<unit>.d/override.conf`, survive package upgrades, and show up in `cat`. |
| Restart policy | `Restart=on-failure`, `RestartSec=`, `StartLimitBurst=` decide whether a crash-looping service is restarted forever or marked failed. |
| `reload` vs `restart` | Reload applies configuration without dropping connections (if the service supports `ExecReload`). Prefer it for config changes. |
| `journalctl -p err` | Priority filter: `emerg alert crit err warning notice info debug`. |
| `--since` / `--until` | Accepts `"2025-10-10 13:00"`, `yesterday`, `"1 hour ago"`. |
| Persistence | By default the journal may be volatile. `Storage=persistent` in `/etc/systemd/journald.conf` (or creating `/var/log/journal`) keeps logs across reboots. |

A minimal service unit worth being able to write:

```ini
# /etc/systemd/system/myapp.service
[Unit]
Description=My application
After=network-online.target
Wants=network-online.target

[Service]
User=myapp
Group=myapp
WorkingDirectory=/opt/myapp/current
EnvironmentFile=-/etc/myapp/env
ExecStart=/opt/myapp/current/bin/myapp --port 8080
ExecReload=/bin/kill -HUP $MAINPID
Restart=on-failure
RestartSec=5
LimitNOFILE=65536
NoNewPrivileges=true
ProtectSystem=strict
ReadWritePaths=/var/lib/myapp
MemoryMax=1G
TimeoutStopSec=30

[Install]
WantedBy=multi-user.target
```

| Directive | Technical explanation |
|---|---|
| `After=` / `Wants=` | Ordering vs dependency are separate. `After` only orders. `Wants` pulls the other unit in (weak), `Requires` is strong. |
| `EnvironmentFile=-` | The `-` means "do not fail if the file is missing". |
| `ExecStart` | Must use an **absolute path**. No shell features (pipes, `$VAR` expansion in the shell sense), so wrap in `/bin/sh -c` only if needed. |
| `Restart=on-failure` | Restarts on non-zero exit, signal or timeout, but not on a clean stop. |
| `LimitNOFILE` | The file descriptor limit **for this service** (`ulimit` in your shell does not apply to services). |
| Sandboxing | `NoNewPrivileges`, `ProtectSystem=strict`, `ReadWritePaths` limit damage. `MemoryMax` is a cgroup limit, so a leak triggers a restart of this service, not a host-wide OOM. |
| `TimeoutStopSec` | Time between `SIGTERM` and `SIGKILL`. Must exceed your graceful shutdown time. |

---

## A6. Performance and resource troubleshooting

### The first 60 seconds (USE method: Utilisation, Saturation, Errors)

```bash
uptime                      # load averages (1, 5, 15 minutes)
dmesg -T | tail -20         # kernel errors: OOM kills, disk errors, NIC resets, segfaults
vmstat 1 5                  # run queue, memory, swap, I/O, CPU split, every second
mpstat -P ALL 1 3           # per-CPU utilisation (is one core pegged?)
pidstat 1 3                 # per-process CPU (and -d for disk, -r for memory)
iostat -xz 1 3              # disk utilisation, queue size, latency
free -h                     # memory: look at "available", not "free"
sar -n DEV 1 3             # network interface throughput
ss -s                       # socket summary
top -bn1 | head -15         # a one-shot snapshot of the busiest processes
```

| Command | What to look for |
|---|---|
| `uptime` | Load average counts processes **running or waiting for CPU, plus (on Linux) those in uninterruptible I/O wait (`D`)**. Compare it with the **CPU count** (`nproc`): load 8 on 8 cores is full, load 8 on 2 cores is overloaded. Rising 1-minute vs 15-minute shows whether it is getting worse. |
| `dmesg -T` | `Out of memory: Killed process`, `I/O error`, `EXT4-fs error`, `nf_conntrack: table full`, `TCP: out of memory`. The kernel tells you what userland logs cannot. |
| `vmstat` | `r` run queue (greater than CPU count means CPU saturation), `b` blocked on I/O, `si`/`so` swap in/out (non-zero constantly means memory pressure), `us sy id wa st` CPU split. High `wa` = waiting on disk. High `st` = noisy neighbour on a VM. |
| `mpstat -P ALL` | One CPU at 100 percent while others idle: a single-threaded bottleneck or IRQ affinity problem. |
| `iostat -x` | `%util` near 100 (for a single spindle) and rising `await` mean the disk is saturated. `r_await`/`w_await` are latency in ms. `aqu-sz` is queue depth. |
| `free -h` | **`available`** estimates memory usable without swapping. Linux uses spare RAM for page cache, so low `free` is normal. Worry when `available` is low and swap is active. |

### CPU, memory and load: symptom to cause

| Symptom | Commands | Likely causes |
|---|---|---|
| High load, low CPU use, high `wa` | `iostat -xz 1`, `pidstat -d 1`, `ps aux \| awk '$8 ~ /D/'` | Slow disk, NFS hang, backup or log storm |
| High load, high `us` | `top`, `pidstat 1`, `perf top` | Runaway process, tight loop, traffic spike |
| High `sy` | `strace -c -p PID`, `pidstat -w 1` | Heavy syscalls, context switching, lock contention, many threads |
| High `st` | `vmstat 1`, `top` | Hypervisor contention. Move or resize the VM |
| Memory "full", swapping | `free -h`, `vmstat 1`, `ps aux --sort=-%mem`, `smem -tk` | Leak, too many workers, undersized instance |
| Process disappears, `137` | `dmesg -T \| grep -i 'killed process'`, `journalctl -k` | **OOM killer**. In containers, the cgroup memory limit |
| Slow, but nothing is "high" | `strace -T -p PID`, `ss -ti`, `curl -w` timings | Waiting on a dependency: DNS, database, upstream API |

```bash
cat /proc/loadavg; cat /proc/meminfo | head -5; cat /proc/cpuinfo | grep -c ^processor
cat /proc/1234/status | grep -E 'Name|State|VmRSS|Threads'
ls /proc/1234/fd | wc -l                           # number of open file descriptors
cat /proc/1234/limits | grep 'open files'          # its descriptor limit
cat /proc/1234/cmdline | tr '\0' ' '; echo         # exact command line (NUL separated)
readlink /proc/1234/cwd; readlink /proc/1234/exe   # working directory and binary
ulimit -n; ulimit -a                               # limits of THIS shell
sysctl vm.swappiness vm.overcommit_memory          # kernel tunables
```

| Part | Technical explanation |
|---|---|
| `/proc/<pid>/` | Live, per-process kernel data: `status`, `fd/`, `limits`, `environ`, `cmdline`, `smaps`. Works even when no tool is installed (minimal containers). |
| Descriptor limits | "Too many open files": compare `ls /proc/PID/fd \| wc -l` with `limits`. Services take limits from systemd (`LimitNOFILE`), not from your shell's `ulimit`. |
| `vm.swappiness` | How eagerly the kernel swaps. Databases often use low values (1 to 10). |
| Overcommit | Linux may allow more memory than exists, then the OOM killer chooses a victim. `oom_score_adj` biases the choice. |

### Tracing: what is this process actually doing?

```bash
strace -f -tt -T -p 1234 -e trace=network,file -o /tmp/strace.out     # attach, follow threads, timestamps, per-call time
strace -c -p 1234                                                     # summary: which syscalls, how many, how long
strace -e trace=openat -f cmd 2>&1 | grep ENOENT                       # which files does it fail to find?
lsof -p 1234                                                          # all open files and sockets of a process
lsof -i :8080                                                         # who owns port 8080
lsof -nP -iTCP -sTCP:LISTEN                                           # all listeners (-n/-P: no DNS, no port names)
lsof +D /var/log                                                      # who has files open under a directory
ltrace -p 1234                                                        # library calls
perf top; perf record -g -p 1234 -- sleep 30; perf report            # CPU profiling with call graphs
```

| Tool | Technical explanation |
|---|---|
| `strace` | Prints each system call with arguments and result. `-f` follows children, `-T` time spent **in** each call, `-tt` wall-clock stamps, `-e` filters. A hang shows as a long-lived `futex`, `poll`, `connect` or `read`. **Overhead is high.** Use sparingly on busy production processes. |
| Reading the output | `connect(...) = -1 ETIMEDOUT`, `openat(...) = -1 ENOENT` (missing file), `EACCES` (permission) pinpoint most configuration bugs in seconds. |
| `lsof` | Maps files, sockets and deleted-but-open files to processes. `lsof -i`, `lsof +L1`, `lsof -p` answer different questions. |
| `perf` | Sampling profiler. Shows which functions consume CPU, with kernel symbols. Flame graphs are built from `perf record -g`. |

---

## A7. Networking troubleshooting

```bash
ip -br a                                  # brief: interfaces, state, addresses
ip r                                      # routing table (default gateway)
ip -s link show eth0                      # RX/TX errors, drops, overruns
ip neigh                                  # ARP/NDP cache
ss -tulpn                                 # listening TCP/UDP sockets with owning process (needs root for -p)
ss -tan state established '( dport = :443 )' | wc -l    # established connections to port 443
ss -tan | awk 'NR>1 {c[$1]++} END {for (s in c) print s, c[s]}'   # connection counts by state
ss -ti dst 10.0.0.5                       # TCP internals to a peer: rtt, retransmits, cwnd
```

| Command | Technical explanation |
|---|---|
| `ip` vs `ifconfig`/`netstat`/`route` | The `iproute2` suite replaced the legacy tools. Interviews expect `ip` and `ss`. |
| `ss -tulpn` | `t` TCP, `u` UDP, `l` listening, `p` process, `n` numeric. First question: **is the service even listening, and on which address?** `127.0.0.1:8080` is reachable only locally. `0.0.0.0` or `*` listens on all interfaces. |
| TCP states | Many `TIME_WAIT` is normal under connection churn. Many `CLOSE_WAIT` = **the local application is not closing sockets** (a bug). Many `SYN_RECV` = SYN flood or full accept backlog. |
| `ss -ti` | Retransmissions and RTT per connection show packet loss and latency to a specific peer. |
| `ip -s link` | Rising `errors` or `dropped` points to cable, driver, MTU or ring-buffer issues. |

### DNS, HTTP, TLS and reachability

```bash
dig +short example.com                    # just the answer
dig example.com A +noall +answer +ttlid   # answer section with TTLs
dig @8.8.8.8 example.com                  # ask a specific resolver (bypass local config)
dig +trace example.com                    # walk the delegation chain from the root
dig -x 93.184.216.34                      # reverse lookup
resolvectl status; cat /etc/resolv.conf   # which resolver this host really uses
getent hosts example.com                  # what the C library (nsswitch: files, dns) returns; mirrors what apps see

curl -sS -o /dev/null -w 'code=%{http_code} dns=%{time_namelookup} connect=%{time_connect} tls=%{time_appconnect} ttfb=%{time_starttransfer} total=%{time_total}\n' https://example.com
curl -v --resolve example.com:443:10.0.0.5 https://example.com/   # test a specific backend IP, with the right Host/SNI
curl -fsS --retry 3 --max-time 10 https://example.com/health      # script-friendly: fail on HTTP errors, retry, time limit
curl -I https://example.com                                       # headers only
curl -H 'Host: app.internal' http://10.0.0.5/                     # virtual-host test against an IP

ping -c 4 10.0.0.1                        # ICMP reachability and latency
mtr -rwc 20 example.com                   # traceroute + ping statistics per hop (loss and latency)
traceroute -n example.com
nc -zv 10.0.0.5 5432                      # is a TCP port reachable? (-z scan only, -v verbose)
timeout 3 bash -c '</dev/tcp/10.0.0.5/5432' && echo open || echo closed   # same, using only bash

echo | openssl s_client -connect example.com:443 -servername example.com 2>/dev/null | openssl x509 -noout -dates -subject -issuer
openssl x509 -in cert.pem -noout -enddate -checkend 1209600       # exit 1 if it expires within 14 days
```

| Command | Technical explanation |
|---|---|
| `dig +short` and `dig @server` | Separates "DNS is wrong" from "my resolver is wrong". Compare the answers of the internal and public resolvers. |
| `getent hosts` | Goes through `nsswitch.conf` (`/etc/hosts`, then DNS), so it matches application behaviour. `dig` only queries DNS and can disagree with what the app sees because of an `/etc/hosts` entry. |
| `curl -w` timings | Splits a slow request into **DNS, TCP connect, TLS handshake, time to first byte, total**. Instantly tells you which phase is slow. |
| `--resolve host:port:ip` | Tests one backend or a new load balancer with the proper SNI and Host header, without changing DNS. |
| `curl -f` | Without `-f`, an HTTP 500 still exits 0. In scripts, use `-fsS` (fail, silent, but show errors). |
| `nc -zv` / `/dev/tcp` | Distinguishes **connection refused** (nothing listening or a REJECT firewall rule, fast) from **timeout** (packets dropped, a DROP rule or routing problem, slow). |
| `mtr` | Per-hop loss. Loss that **starts at a hop and continues** to the end is real. Loss only at one middle hop is often ICMP rate-limiting. |
| `openssl x509 -checkend` | Non-interactive certificate expiry check, suitable for monitoring scripts. |

### Packet capture and firewalls

```bash
sudo tcpdump -i eth0 -nn 'tcp port 443 and host 10.0.0.5' -c 20        # first 20 matching packets
sudo tcpdump -i any -nn port 53 -w /tmp/dns.pcap                       # save for Wireshark
sudo tcpdump -i eth0 -nn 'tcp[tcpflags] & (tcp-syn) != 0 and tcp[tcpflags] & (tcp-ack) == 0'   # SYNs without ACK

sudo nft list ruleset | head -50          # modern firewall (nftables)
sudo iptables -L -n -v --line-numbers     # legacy view; also: -t nat
sudo ufw status verbose                   # Ubuntu front end
sudo firewall-cmd --list-all              # RHEL front end (firewalld)
sudo conntrack -S; cat /proc/sys/net/netfilter/nf_conntrack_count /proc/sys/net/netfilter/nf_conntrack_max
```

| Command | Technical explanation |
|---|---|
| `tcpdump -nn` | `-n` no DNS lookups, `-nn` also no port names. Lookups slow capture and can generate their own traffic. Filter early (BPF) to avoid dropping packets on busy hosts. |
| What a capture proves | **SYN with no SYN-ACK**: dropped or filtered. **SYN then RST**: nothing listening. **Retransmissions**: loss. Established but no data: application layer. |
| `nft` / `iptables` | Rules are evaluated top to bottom. `-v` shows hit counters, so you can see which rule is matching. Persisted rules live outside the running ruleset (`/etc/nftables.conf`, `iptables-save`). |
| conntrack | A full table (`nf_conntrack: table full, dropping packet` in `dmesg`) silently drops new connections on busy NAT or Kubernetes nodes. |

### "Service unreachable" checklist (walk the layers)

| Layer | Check | Command |
|---|---|---|
| App | Is it running and healthy? | `systemctl status`, `journalctl -u` |
| Socket | Listening on the right address and port? | `ss -tulpn \| grep :8080` |
| Local firewall | Allowed? | `nft list ruleset`, `ufw status` |
| Name | Does it resolve to the right IP? | `dig +short`, `getent hosts` |
| Route | Packets leave, and a path exists? | `ip r get 10.0.0.5`, `mtr` |
| Remote port | Reachable from the client? | `nc -zv host port` (refused vs timeout) |
| TLS | Valid and trusted? | `openssl s_client`, `curl -v` |
| Application protocol | Right response? | `curl -i`, logs on both sides |
| Capacity | Backlog, conntrack, file descriptors? | `ss -s`, `dmesg`, `ls /proc/PID/fd \| wc -l` |

---

## A8. Storage, packages, scheduling and system configuration

### Disks, filesystems and LVM

```bash
lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINT,UUID           # block device tree
blkid                                                    # UUIDs and filesystem types
findmnt /var; findmnt --verify                           # where is this mounted? Are my fstab entries sane?
mount | column -t | head; cat /proc/mounts
sudo mount -o remount,ro /data                           # change mount options live
sudo mount -a                                            # apply /etc/fstab (test new entries BEFORE rebooting)

# LVM: grow a volume and its filesystem online
sudo pvs; sudo vgs; sudo lvs                             # physical volumes, volume groups, logical volumes
sudo lvextend -r -L +10G /dev/vg0/data                   # -r also resizes the filesystem
sudo resize2fs /dev/vg0/data                             # ext4 grow (when -r was not used)
sudo xfs_growfs /data                                    # XFS grows by MOUNT POINT, and can never shrink
sudo growpart /dev/nvme0n1 1                             # extend a partition after the cloud disk was enlarged
sudo fsck -n /dev/sdb1                                   # check (-n: read-only), on an UNMOUNTED filesystem
sudo smartctl -a /dev/sda                                # disk health (SMART)
```

```text
# /etc/fstab (six fields)
UUID=3f2c-...  /data  ext4  defaults,noatime,nofail  0  2
# device   mount point   type   options   dump   fsck-order
```

| Part | Technical explanation |
|---|---|
| UUID in fstab | Device names (`/dev/sdb`) can change between boots. UUIDs do not. |
| `nofail` | Boot continues if the disk is missing. Without it a missing data disk drops the host into emergency mode. |
| `noatime` | Skips updating access time on reads, reducing writes. |
| `mount -a` | Tests fstab immediately. **Never reboot with an untested fstab edit.** |
| Online growth | Cloud: grow the volume, `growpart`, `pvresize` (if LVM), `lvextend -r`, or `resize2fs` / `xfs_growfs`. Know that XFS cannot be shrunk and ext4 shrinking needs the filesystem unmounted. |
| `fsck` | Only on unmounted (or read-only) filesystems. Running it on a live mounted filesystem can corrupt it. |

### Packages and kernel settings

```bash
# Debian / Ubuntu
apt list --installed | grep nginx; apt-cache policy nginx; dpkg -L nginx; dpkg -S /usr/sbin/nginx
sudo apt update && sudo apt install -y nginx; sudo apt-mark hold nginx; sudo apt autoremove
# RHEL / Rocky / Amazon Linux
dnf list installed | grep nginx; dnf provides '*/nginx.conf'; rpm -ql nginx; rpm -qf /usr/sbin/nginx
sudo dnf install -y nginx; sudo dnf versionlock add nginx; sudo dnf history

sysctl net.ipv4.ip_local_port_range net.core.somaxconn          # read tunables
sudo sysctl -w net.core.somaxconn=4096                          # change live (lost at reboot)
echo 'net.core.somaxconn = 4096' | sudo tee /etc/sysctl.d/90-tuning.conf && sudo sysctl --system   # persist
uname -r; cat /etc/os-release; hostnamectl; timedatectl; chronyc tracking     # identity, kernel, time sync
```

| Part | Technical explanation |
|---|---|
| "Which package owns this file?" | `dpkg -S path` / `rpm -qf path`. "What does this package install?" `dpkg -L` / `rpm -ql`. |
| Holding versions | `apt-mark hold` / `dnf versionlock` stop an unplanned database or kernel upgrade. |
| `sysctl -w` vs `/etc/sysctl.d` | `-w` is runtime-only. Persist in a drop-in file and apply with `sysctl --system`. |
| Time | Clock drift breaks TLS, Kerberos, log correlation and distributed systems. `chronyc tracking` shows the offset. |

### Scheduling: cron and systemd timers

```text
# crontab -e   (minute hour day-of-month month day-of-week  command)
*/5 * * * *   /usr/local/bin/healthcheck.sh >> /var/log/healthcheck.log 2>&1
0 2 * * *     flock -n /run/backup.lock /usr/local/bin/backup.sh
@reboot       /usr/local/bin/on-boot.sh
```

```ini
# /etc/systemd/system/backup.timer  (paired with backup.service)
[Timer]
OnCalendar=*-*-* 02:00:00
Persistent=true
RandomizedDelaySec=300

[Install]
WantedBy=timers.target
```

| Part | Technical explanation |
|---|---|
| Cron environment | Cron runs with a **minimal environment** (tiny `PATH`, no profile, different `umask`, `/bin/sh`). Use absolute paths and set `PATH` at the top of the crontab. The #1 reason a script works by hand but not from cron. |
| Redirect output | Without `>> log 2>&1`, output is mailed (or lost). Always capture it. |
| `%` in crontab | A literal `%` must be escaped (`\%`), as it means newline. Matters for `date +%F`. |
| `flock -n` | Prevents overlapping runs if a job takes longer than its interval (see B8). |
| systemd timer advantages | Logs in the journal, `Persistent=true` (runs missed jobs after downtime), `RandomizedDelaySec` (avoids every host hitting a service at the same second), dependencies and resource controls. |
| Test the schedule | `systemd-analyze calendar 'Mon..Fri 02:00'` shows the next run times. |

### Logs and logrotate

```bash
ls -lh /var/log; sudo tail -F /var/log/syslog /var/log/auth.log       # Debian; RHEL: /var/log/messages, /var/log/secure
sudo grep 'Failed password' /var/log/auth.log | awk '{print $(NF-3)}' | sort | uniq -c | sort -rn | head   # brute-force sources
last reboot | head -3; who -b                                          # last boot time
```

```text
# /etc/logrotate.d/myapp
/var/log/myapp/*.log {
    daily
    rotate 14
    compress
    delaycompress
    missingok
    notifempty
    create 0640 myapp myapp
    sharedscripts
    postrotate
        systemctl kill -s HUP myapp.service
    endscript
}
```

| Directive | Technical explanation |
|---|---|
| `delaycompress` | Compress the file **one rotation later**, so a process still writing to the just-rotated file is safe. |
| `postrotate` + `HUP` | Tells the app to **reopen** its log file. Without it, the app keeps writing to the rotated (renamed) file. Alternatively `copytruncate`, which risks losing a few lines. |
| `missingok`, `notifempty` | Do not fail on a missing log, and skip empty ones. |
| Test | `logrotate -d /etc/logrotate.d/myapp` (debug, dry run) and `-f` to force. |

### SELinux in one minute (RHEL family)

```bash
getenforce; sestatus                            # Enforcing / Permissive / Disabled
ls -Z /srv/web; ps -eZ | grep nginx             # security contexts
sudo ausearch -m avc -ts recent                 # recent denials
sudo semanage fcontext -a -t httpd_sys_content_t '/srv/web(/.*)?' && sudo restorecon -Rv /srv/web   # label a path properly
sudo setsebool -P httpd_can_network_connect 1   # persistent boolean
```

Never "fix" a denial with `setenforce 0` and leave it. Read the denial, then label the files or set the boolean. `setenforce 0` is a **diagnostic** (if the problem disappears, it was SELinux).

---

## A9. Incident triage runbooks

### "The server is slow": the first 60 seconds

```bash
uptime                 # 1. load trend (rising? vs nproc)
dmesg -T | tail        # 2. kernel errors: OOM, disk, network
vmstat 1 5             # 3. r / b / si / so / wa / st: CPU, memory or I/O?
mpstat -P ALL 1 2      # 4. one hot CPU?
pidstat 1 3            # 5. which process?
iostat -xz 1 3         # 6. disk latency and utilisation
free -h                # 7. memory (available) and swap
sar -n DEV,TCP,ETCP 1 3   # 8. network throughput, retransmits
top -c                 # 9. confirm with the live view
```

Decision tree:

| Finding | Next step |
|---|---|
| High `us` in one process | `perf top -p`, thread dump or profiler, recent deploy? Roll back. |
| High `wa`, `iostat` util high | `pidstat -d`, `iotop`, find the heavy writer (backup, logging, swap). |
| `si/so` active, `available` low | Memory pressure. Find the growth, check for leaks, add RAM, tune workers. |
| Everything quiet, app slow | The wait is elsewhere: `strace -T`, `ss -ti`, `curl -w`, check downstream (DB, DNS, API). |
| Recent change | Always ask "what changed?" first: deploys, config, traffic, certificates, cron, time. |

### "Disk is full"

```bash
df -hT; df -i                          # bytes or inodes? which filesystem?
sudo du -xh --max-depth=1 / 2>/dev/null | sort -h | tail      # biggest top-level directories (one filesystem)
sudo du -xh --max-depth=1 /var | sort -h | tail
sudo lsof +L1 | head                   # deleted files still held open (space not freed)
journalctl --disk-usage; sudo journalctl --vacuum-time=7d
sudo find /var/log -type f -name '*.log' -size +100M -exec ls -lh {} +
sudo truncate -s 0 /var/log/huge.log   # free space NOW without breaking the writer; then fix rotation
```

Order: find the culprit, free space safely (truncate, vacuum, remove old artifacts), restart processes holding deleted files, then fix the **cause** (rotation, retention, quotas) and add an alert at 80 percent.

### "A service will not start / keeps restarting"

```bash
systemctl status myapp -l --no-pager              # exit code, signal, last log lines
journalctl -u myapp -n 200 --no-pager             # full recent log
systemctl cat myapp                               # the effective unit (with drop-ins)
sudo -u myapp /opt/myapp/bin/myapp --check        # run it by hand as the service user
ss -tulpn | grep :8080                            # is the port already taken?
namei -l /opt/myapp/conf/app.yml                  # can the service user traverse the path?
strace -f -e trace=openat,connect -o /tmp/s.out /opt/myapp/bin/myapp   # what does it fail to open or reach?
```

| Exit status | Meaning |
|---|---|
| `127` | Command not found: wrong path in `ExecStart`, missing interpreter, bad shebang (including CRLF line endings: `^M: bad interpreter`) |
| `126` | Not executable (permissions, `noexec` mount) |
| `203/EXEC` | systemd could not execute `ExecStart` (path, permissions, SELinux) |
| `137` | `SIGKILL`: OOM killer or a `MemoryMax` limit |
| `143` | `SIGTERM`: stopped by something (often normal) |
| `1`/`2` | Application error: read its logs |

### "I cannot SSH in"

| Check | Command |
|---|---|
| Reachable at all? | `nc -zv host 22`, `ping`, console or cloud serial console |
| Verbose client | `ssh -vvv user@host` (shows key offered, auth methods, where it stops) |
| Server side | `sudo journalctl -u ssh -n 50`, `/var/log/auth.log` (`Authentication refused: bad ownership` = permissions) |
| Config | `sudo sshd -T \| grep -Ei 'permitroot\|passwordauth\|allowusers'` |
| Locked out | Cloud console, rescue mode, or instance user data to re-inject a key. Hence: **keep a second session open while changing SSH or firewall rules**. |

# Part B: Bash scripting

## B1. Plan before you write

A production script runs unattended, on many hosts, as root, at 3 a.m. Planning decides whether a mistake costs seconds or an outage.

### B1.1 Should this be a Bash script at all?

| Use Bash when | Use Python (or another language) when |
|---|---|
| Gluing commands together: files, processes, pipes, `systemctl`, `curl`, `ssh` | You need real data structures, JSON/YAML parsing, HTTP APIs with retries, or cloud SDKs |
| The script is short (under about 100 lines) and linear | It grows beyond a few hundred lines, or has nested data or complex logic |
| It must run anywhere with no dependencies (bootstrap, init, containers, CI steps) | You need unit tests with mocks, concurrency beyond simple background jobs, or heavy numeric work |
| Startup time and simplicity matter | Correctness under unusual input matters more than brevity (Bash quoting rules are unforgiving) |

A good rule: **the moment you reach for associative arrays of arrays, JSON built by string concatenation, or `eval`, switch language.** Knowing where Bash stops is part of seniority.

### B1.2 The planning checklist (also the clarifying questions to ask in an interview)

| Question | Why it matters | Example answer |
|---|---|---|
| **Goal and contract**: inputs, outputs, options, exit codes | Cron, CI and other scripts depend on the contract | "Reports filesystems above a threshold. Exit 0 ok, 1 alert, 2 usage error, 3 runtime error." |
| **Where does it run**: which distros, which Bash version, root or not, cron or interactive? | Decides portability, `sudo`, environment assumptions | "Ubuntu and RHEL, Bash 4.4+, run by cron as root" |
| **Failure modes**: what can go wrong, and what then? | Decides retries, timeouts, cleanup, partial-failure behaviour | "df missing, bad option, webhook down, two runs overlapping" |
| **Idempotency**: is it safe to run twice or concurrently? | Schedulers and retries re-run things | "Read-only report, but locked so runs never overlap" |
| **Blast radius**: what can it damage? | Decides `--dry-run`, confirmations, limits | "Read-only. A cleanup script gets dry-run default and a max-delete limit." |
| **Observability**: how will I know it ran and what it did? | Logs, exit codes, metrics | "Logs to stderr with timestamps, results to stdout, non-zero exit on alert" |
| **Security**: privileges, secrets, untrusted input | Scripts as root are an attack surface | "No secrets in arguments, validate all input, quote everything, private temp files" |
| **Testability**: how do I prove it works? | Shapes code into functions with injectable dependencies | "`DF_CMD` override lets tests feed fake `df` output" |
| **Delivery**: how does it get to hosts? | Packaging, versioning, config management | "Deployed by Ansible from Git, versioned, linted in CI" |

### B1.3 Design principles

| Principle | Reason |
|---|---|
| **Results to stdout, logs and errors to stderr** | Lets callers pipe results (`tool \| jq`) without log noise, and lets cron mail only the errors. |
| **Meaningful exit codes**, documented | The only reliable way for another program to know what happened. |
| **Fail fast and loudly** (strict mode, validate input early) | A script that continues after an error does damage. |
| **Small functions, one job each**, `main()` at the bottom | Testable, readable, reusable by `source`. |
| **Inject dependencies** (commands and paths via variables) | Tests can substitute fakes (`DF_CMD`, `CURL`, `STATE_DIR`). |
| **Quote everything**, use arrays for lists of arguments | The single biggest source of Bash bugs and vulnerabilities. |
| **Idempotent and safe by default**: `--dry-run`, locks, atomic writes | Operations are repeated, interrupted and run concurrently in real life. |
| **Clean up on every exit path** (`trap ... EXIT`) | Temp files, locks and partial output must not leak. |
| **No hard-coded environment assumptions** | Absolute paths for tools in cron contexts, `command -v` checks for dependencies, locale set where parsing depends on it. |

### B1.4 A one-page design template

```text
Script:        diskwatch.sh
Purpose:       report filesystems above a usage threshold; optionally notify a webhook
Inputs:        options -t PERCENT, -x MOUNT (repeatable), -j (JSON), -w URL, -v, -h
Outputs:       report on stdout (text or JSON); logs on stderr
Exit codes:    0 all ok, 1 one or more filesystems above threshold, 2 usage error, 3 runtime error
Environment:   DF_CMD (override df for tests), LOCK_FILE
Failure modes: df failure, invalid threshold, overlapping runs, webhook unreachable (retried, not fatal)
Safety:        read-only; flock prevents overlapping runs; private temp dir cleaned on exit
Testing:       fake df via DF_CMD, fake curl via PATH, shellcheck in CI
Delivery:      Git repo, deployed by config management, run by a systemd timer
```

---

## B2. The mental model: how Bash really works

### B2.1 Bash is a macro processor first

Bash reads a line, **expands** it, and only then runs the command. The command never sees quotes, globs or variables, only the final words. Expansion happens in a fixed order:

| Step | Expansion | Example |
|---|---|---|
| 1 | **Brace** expansion | `file{1..3}.txt` becomes `file1.txt file2.txt file3.txt` |
| 2 | **Tilde** expansion | `~` becomes `/home/alice` |
| 3 | **Parameter**, **arithmetic**, **command substitution** (left to right) | `$name`, `$((2+3))`, `$(date)` |
| 4 | **Word splitting** (on `$IFS`, only on the results of step 3 that were **not quoted**) | `$files` with spaces becomes several words |
| 5 | **Pathname expansion** (globbing) of unquoted words | `*.log` becomes the matching file names |
| 6 | **Quote removal** | the quotes you typed disappear |

This order explains most Bash surprises: an **unquoted** variable undergoes word splitting **and** globbing, so a value of `my file.txt` becomes two words, and a value of `*` becomes every file in the directory.

### B2.2 Quoting rules

| Form | Meaning |
|---|---|
| `'single'` | Everything literal. No expansion at all. A single quote cannot appear inside. |
| `"double"` | Prevents word splitting and globbing. Still expands `$var`, `$(cmd)`, `$((n))`, backticks and `\`-escapes of `$ " \ ``. **This is the default you should use.** |
| `$'...'` | ANSI-C quoting: `$'\n'` newline, `$'\t'` tab. |
| `\c` | Escapes one character. |
| `"$@"` | Each positional parameter as its own word (preserving spaces). Almost always what you want. |
| `"$*"` | All parameters joined into one word (separated by the first character of `IFS`). |

### B2.3 Commands, builtins, subshells, exit status

| Concept | Technical explanation |
|---|---|
| **Command types** | Alias, function, **builtin** (runs inside the shell: `cd`, `read`, `echo`, `printf`, `test`), keyword (`if`, `[[`), or an **external** program found via `$PATH` (forks a new process). Builtins are far faster: a loop calling `expr` or `date` forks per iteration. |
| **Subshell** | A forked copy of the shell: `( cmd )`, `$( cmd )`, each side of a pipeline, background jobs `cmd &`. **Changes made inside (variables, `cd`) are lost** when it ends. |
| **Group** | `{ cmd1; cmd2; }` runs in the **current** shell (note the required space and `;`). Use it to redirect several commands together. |
| **Exit status** | `$?` holds the last command's status. `0` is true. Control flow (`if`, `&&`, `\|\|`) tests the status. `!` negates it. |
| **Lists** | `a && b` (b if a succeeded), `a \|\| b` (b if a failed), `a ; b` (sequential), `a & b` (a in background). `A && B \|\| C` is **not** if/else: C also runs if B fails. |
| **Environment** | `export VAR` marks a variable to be inherited by child processes. Plain variables are shell-local. `VAR=x cmd` sets it for that command only. |
| **Source vs execute** | `./script.sh` runs a **child process** (cannot change your shell). `source script.sh` (or `. script.sh`) runs in the **current** shell (used for loading functions and environment). |

```bash
#!/usr/bin/env bash
# RUN
cd "$(mktemp -d)"

# 1. A pipeline's right-hand side is a subshell: variable changes are lost
count=0
printf 'a\nb\nc\n' | while read -r _; do count=$((count + 1)); done
[[ $count -eq 0 ]]                                     # still 0!

# Fix: feed the loop from a process substitution (loop runs in the current shell)
count=0
while read -r _; do count=$((count + 1)); done < <(printf 'a\nb\nc\n')
[[ $count -eq 3 ]]

# 2. cd inside a subshell does not affect the parent
start=$PWD
( cd /tmp && true )
[[ $PWD == "$start" ]]

# 3. Group vs subshell
{ x=inside; }
[[ ${x:-unset} == inside ]]
( y=inside )
[[ ${y:-unset} == unset ]]

# 4. A && B || C is NOT if/then/else
out=$(true && false || echo "C ran")
[[ $out == "C ran" ]]                                   # B failed, so C ran too

# 5. Temporary environment for one command only
[[ $(FOO=bar bash -c 'echo "$FOO"') == bar ]]
[[ -z ${FOO:-} ]]

echo "mental model ok"
```

| Part | Technical explanation |
|---|---|
| `cmd \| while read` | The loop body runs in a **subshell**, so `count` changes vanish. The classic "my counter is always 0" bug. `< <(cmd)` or a here-string keeps the loop in the main shell. (Bash 4.2+ `shopt -s lastpipe` is another fix, valid only when job control is off, as in scripts.) |
| `( cd dir && ... )` | Isolate a directory change without having to `cd -` back. A very common, safe idiom. |
| `{ ...; }` | Current shell: variable assignments persist. |
| `A && B \|\| C` | Use `if A; then B; else C; fi` when B can fail. |
| `FOO=bar cmd` | Scoped environment. No lasting effect on the shell. |

### B2.4 Debugging the shell itself

```bash
bash -n script.sh            # syntax check only; runs nothing
bash -x script.sh            # trace: print each command after expansion, prefixed with +
bash -x script.sh 2>&1 | less
set -x; some_command; set +x # trace just a region
PS4='+ ${BASH_SOURCE##*/}:${LINENO}:${FUNCNAME[0]:-main}: ' bash -x script.sh   # useful trace prefix
```

`bash -x` shows exactly what the command received after expansion. It is the fastest way to see a quoting or splitting bug.

---

## B3. Your first scripts and strict mode

### B3.1 Script anatomy

```bash
#!/usr/bin/env bash
# RUN
# greet.sh - print a greeting.
# Usage: greet.sh [NAME]
set -euo pipefail

name=${1:-world}            # first argument, default "world"
echo "hello, ${name}"
```

| Part | Technical explanation |
|---|---|
| `#!/usr/bin/env bash` | **Shebang**. The kernel reads the first two bytes (`#!`) and runs the named interpreter with the script as argument. `env bash` finds Bash on `PATH` (works where Bash is not in `/bin`, such as macOS or NixOS). `#!/bin/bash` is also common on servers where the path is fixed. Use `#!/bin/sh` **only** for POSIX-sh scripts. |
| Executable bit | `chmod +x script.sh`, then `./script.sh`. Alternatively `bash script.sh` (shebang unused). |
| Windows line endings | A script saved with CRLF fails with `bad interpreter: /usr/bin/env: bash\r`. Fix with `dos2unix` or `sed -i 's/\r$//'`, and configure the editor and Git (`.gitattributes`: `*.sh text eol=lf`). |
| Header comment | Name, purpose, usage. The first thing a maintainer reads. |
| `${1:-world}` | Positional parameter 1, or `world` if unset **or empty**. |
| `"${name}"` | Quote expansions. Braces delimit the name (`${name}_suffix`). |

### B3.2 Strict mode: what it does and its traps

```bash
#!/usr/bin/env bash
# RUN
set -u
t() { bash -c "$1" 2>&1 || true; }       # run a snippet in a fresh shell, capture all output

# Without strict mode, errors are ignored and the script plows on
[[ $(t 'echo start; false; echo "after false"') == $'start\nafter false' ]]

# -e: exit immediately when a command fails
[[ $(t 'set -e; echo start; false; echo "after false"') == start ]]

# -u: treat unset variables as errors (catches typos)
out=$(t 'set -u; echo "${TYPO_VAR}"; echo done')
[[ $out == *'unbound variable'* && $out != *done* ]]
[[ $(t 'echo "[$TYPO_VAR]"') == '[]' ]]                     # without -u: silently empty (rm -rf "$DIR/" disasters)

# pipefail: a pipeline fails if ANY stage fails
[[ $(t 'false | true; echo "status=$?"') == status=0 ]]
[[ $(t 'set -o pipefail; false | true; echo "status=$?"') == status=1 ]]

# ---- Known traps of -e ----
# (1) ((i++)) returns 1 when the old value is 0, so it ABORTS the script
[[ $(t 'set -e; i=0; ((i++)); echo reached') == '' ]]
[[ $(t 'set -e; i=0; i=$((i + 1)); echo reached') == reached ]]         # safe form

# (2) Inside "if", "||", "&&" and "!" contexts, -e is IGNORED, even inside functions
[[ $(t 'set -e; f() { false; echo "still ran"; }; f || echo handled') == 'still ran' ]]

# (3) "local x=$(cmd)" masks the failure of cmd (local itself succeeds)
[[ $(t 'set -e; f() { local x=$(false); echo reached; }; f') == reached ]]
[[ $(t 'set -e; f() { local x; x=$(false); echo reached; }; f') == '' ]]  # declare first, assign second

# (4) grep returning 1 ("no match") aborts the script
[[ $(t 'set -e; echo a; grep -q nomatch /dev/null; echo b') == a ]]
[[ $(t 'set -e; echo a; grep -q nomatch /dev/null || true; echo b') == $'a\nb' ]]

echo "strict mode ok"
```

| Option | Technical explanation |
|---|---|
| `set -e` (`errexit`) | Exit when a simple command returns non-zero. **Not a safety net**: it is ignored in conditions (`if`, `while`, `&&`, `\|\|`, `!`), in all but the last command of a pipeline (without `pipefail`), and in command substitutions unless `inherit_errexit` is set. Treat it as a backstop, and still handle expected failures explicitly (`cmd \|\| handle`). |
| `set -u` (`nounset`) | Referencing an unset variable is an error. Catches typos and `rm -rf "$UNSET/"`. Use `${var:-}` where emptiness is acceptable. |
| `set -o pipefail` | A pipeline's status becomes the **rightmost non-zero** status. Without it, `failing_cmd \| tee log` reports success. |
| `set -E` (`errtrace`) | Makes the `ERR` trap fire inside functions and subshells too. Pair with `trap ... ERR`. |
| `shopt -s inherit_errexit` (Bash 4.4+) | Command substitutions inherit `-e`. |
| The "unofficial strict mode" | `set -Eeuo pipefail`. Widely used, but understand the traps above. Many experts prefer explicit error handling for important steps (`cmd \|\| die "..."`) **plus** strict mode as a backstop. |
| Safe increments | `i=$((i + 1))` or `(( ++i ))` (pre-increment returns the new value). Avoid `((i++))` under `-e` when `i` may be 0. |
| `local` masking | Always declare, then assign: `local x; x=$(cmd)`. Same for `export`, `readonly`. ShellCheck warns about it (SC2155). |

### B3.3 Exit codes and `$?`

```bash
#!/usr/bin/env bash
# RUN
ok()   { return 0; }
fail() { return 3; }

ok;   [[ $? -eq 0 ]]
fail; code=$?; [[ $code -eq 3 ]]                 # capture $? IMMEDIATELY: any later command overwrites it
if fail; then :; else [[ $? -eq 3 ]]; fi         # in the else branch, $? is still the condition's status
fail || code=$?;  [[ $code -eq 3 ]]              # the "capture failure under set -e" idiom

# exit codes of common situations
bash -c 'exit 7';        [[ $? -eq 7 ]]
bash -c 'nonexistent_cmd_xyz' 2>/dev/null; [[ $? -eq 127 ]]
bash -c 'kill -9 $$';    [[ $? -eq 137 ]]        # 128 + 9
echo "exit codes ok"
```

| Convention | Meaning |
|---|---|
| `0` | Success |
| `1` | General error (also: `grep` found nothing, `diff` found differences) |
| `2` | Misuse of a builtin or command usage error (use it for your usage errors, as `grep`/`getopt` do) |
| `126`, `127` | Found but not executable; command not found |
| `128 + N` | Killed by signal N (130 = Ctrl-C, 137 = SIGKILL, 143 = SIGTERM) |
| `64` to `78` | `sysexits.h` values (`EX_USAGE=64`, `EX_UNAVAILABLE=69`), occasionally used. Avoid values above 255 (they wrap modulo 256). |

---

## B4. Variables, parameters, arrays and string operations

### B4.1 Variables, scope and quoting

```bash
#!/usr/bin/env bash
# RUN
set -euo pipefail
cd "$(mktemp -d)"

greeting="hello world"                 # no spaces around =
readonly VERSION=1.2.3                 # constant: assignment now fails
export LOG_LEVEL=info                  # visible to child processes

# Why quoting matters: word splitting and globbing
touch "my file.txt" other.txt
count_args() { echo "$#"; }
f="my file.txt"
[[ $(count_args $f) == 2 ]]            # UNQUOTED: split into two words, "my" and "file.txt"
[[ $(count_args "$f") == 1 ]]          # quoted: one word
star="*"
[[ $(count_args $star) -ge 2 ]]        # unquoted "*" expands to every file name!
[[ $(count_args "$star") == 1 ]]

# Local scope
x=global
f1() { local x=local; echo "$x"; }
[[ $(f1) == local && $x == global ]]

# Positional parameters
set -- "a b" c "d e f"                 # simulate: script.sh "a b" c "d e f"
[[ $# == 3 ]]
[[ $(printf '[%s]' "$@") == '[a b][c][d e f]' ]]     # "$@": each argument preserved
[[ $(printf '[%s]' "$*") == '[a b c d e f]' ]]       # "$*": one joined string
[[ $(printf '[%s]' $@) == '[a][b][c][d][e][f]' ]]    # unquoted $@: re-split. Almost always a bug.

# Special parameters
bash -c 'echo "$0 $1"' name arg1 | grep -q 'name arg1'
sleep 0 & pid=$!                       # $! = PID of the last background job
wait "$pid"; [[ $? -eq 0 ]]
[[ -n $$ ]]                            # $$ = PID of this shell
echo "variables ok"
```

| Concept | Technical explanation |
|---|---|
| Assignment | `name=value` with **no spaces**. `name = value` runs a command called `name`. |
| `readonly` / `declare -r` | Constants. Use for versions, paths, exit codes. |
| `export` | Copies the variable into the environment of every child. Do not export secrets you do not need to pass on, because every child (and `/proc/PID/environ`) can read them. |
| Word splitting and globbing | Unquoted `$var` is split on `IFS` (space, tab, newline by default) and then each word is glob-expanded. **Quote every expansion** unless you deliberately want splitting. |
| `"$@"` | The correct way to forward arguments (`exec cmd "$@"`). Unquoted `$@` or `$*` re-splits them. |
| `$#`, `$0`, `$1..$9`, `${10}` | Argument count, script name, arguments (two digits need braces). |
| `$?`, `$$`, `$!` | Last exit status, shell PID, last background PID. |
| `shift`, `set --` | `shift` drops `$1`. `set -- a b c` replaces the positional parameters. |
| `local` | Function-scoped variable. **Bash variables are global by default.** Declare `local` for everything inside functions to avoid clobbering the caller's variables. |

### B4.2 Parameter expansion: the built-in string toolkit

```bash
#!/usr/bin/env bash
# RUN
set -euo pipefail

path=/var/log/app/error.log.gz
[[ ${path##*/}  == error.log.gz ]]            # basename: remove longest prefix up to the last "/"
[[ ${path%/*}   == /var/log/app ]]            # dirname: remove shortest suffix from the last "/"
[[ ${path%.gz}  == /var/log/app/error.log ]]  # strip a known extension
[[ ${path##*.}  == gz ]]                      # extension: longest prefix up to the last "."
[[ ${path%%.*}  == /var/log/app/error ]]      # remove from the FIRST "." in the tail (longest suffix match)
[[ ${path/log/LOG}  == /var/LOG/app/error.log.gz ]]    # replace FIRST match
[[ ${path//log/LOG} == /var/LOG/app/error.LOG.gz ]]    # replace ALL matches
[[ ${#path} == 25 ]]                          # length
[[ ${path:5:3} == log ]]                      # substring: offset 5, length 3
[[ ${path: -2} == gz ]]                       # last 2 characters (note the space before "-")

# Defaults and checks
unset maybe; empty=""
[[ ${maybe:-fallback} == fallback ]]          # use default if unset OR empty
[[ ${empty:-fallback} == fallback ]]
[[ ${empty-fallback} == "" ]]                 # without the colon: default only if UNSET
[[ ${maybe:=assigned} == assigned && $maybe == assigned ]]      # also ASSIGNS the default
[[ ${maybe:+alt} == alt ]]                    # alt value if set and non-empty
( : "${REQUIRED:?REQUIRED must be set}" ) 2>/dev/null && exit 1 || true   # abort with a message if unset

# Case conversion (Bash 4+)
s="Hello World"
[[ ${s^^} == "HELLO WORLD" && ${s,,} == "hello world" && ${s^} == "Hello World" ]]

# Quoting a value so it can be re-used safely as shell input
v="it's a \"test\""
eval "copy=$(printf '%q' "$v")"               # printf %q produces a shell-safe form (eval used ONLY for the demo)
[[ $copy == "$v" ]]
echo "parameter expansion ok"
```

| Expansion | Meaning |
|---|---|
| `${var#pat}` / `${var##pat}` | Remove the **shortest** / **longest** match of `pat` from the **front**. |
| `${var%pat}` / `${var%%pat}` | Remove the shortest / longest match from the **end**. |
| `${var/pat/rep}` / `${var//pat/rep}` | Replace the first / every match. `${var/#pat/rep}` anchors at the start, `${var/%pat/rep}` at the end. |
| `${#var}` | Length in characters (`${#arr[@]}` is the element count). |
| `${var:offset:len}` | Substring. A negative offset needs a space or parentheses: `${var: -3}`. |
| `${var:-d}` / `${var-d}` | Default if unset-or-empty / only if unset. |
| `${var:=d}` | Default **and assign**. |
| `${var:?msg}` | **Abort** with `msg` if unset or empty. The idiomatic "required variable" check. |
| `${var:+alt}` | `alt` if set and non-empty, else empty. Useful for optional flags: `${verbose:+-v}`. |
| `${var^^}`, `${var,,}` | Upper and lower case (Bash 4). |
| Why prefer these over `basename`, `dirname`, `sed` | They are **builtins**: no fork, no process, and faster by orders of magnitude inside loops. |

### B4.3 Arrays and associative arrays

```bash
#!/usr/bin/env bash
# RUN
set -euo pipefail

# Indexed arrays
hosts=(web1 web2 "db 1")                 # an element may contain spaces
hosts+=(cache1)                          # append
[[ ${#hosts[@]} == 4 ]]                  # element count
[[ ${hosts[2]} == "db 1" ]]
[[ ${hosts[-1]} == cache1 ]]             # negative index counts from the end (Bash 4.3+)
[[ "${hosts[*]:0:2}" == "web1 web2" ]]   # slice: offset 0, length 2
unset 'hosts[0]'                         # delete an element: indices do NOT renumber
[[ ${!hosts[@]} == "1 2 3" ]]            # the list of remaining indices

for h in "${hosts[@]}"; do :; done       # ALWAYS quote "${arr[@]}": one word per element

# Build a command as an array: no quoting or splitting problems
args=(-q --max-time 5)
[[ -n $(command -v curl) ]] && args+=(--fail)
printf -v joined '%s ' "${args[@]}"
[[ $joined == "-q --max-time 5 --fail " ]]

# Fill an array from command output, one element per line (Bash 4)
mapfile -t lines < <(printf 'one\ntwo words\nthree\n')
[[ ${#lines[@]} == 3 && ${lines[1]} == "two words" ]]

# Fill an array from a glob safely
cd "$(mktemp -d)"; touch a.log "b c.log"
shopt -s nullglob                        # a non-matching glob expands to nothing (default: stays literal)
logs=(*.log)
[[ ${#logs[@]} == 2 ]]
shopt -u nullglob

# Associative arrays (Bash 4+)
declare -A port=([http]=80 [https]=443)
port[ssh]=22
[[ ${port[https]} == 443 ]]
[[ -v port[ssh] ]]                       # does the KEY exist?
[[ ! -v port[telnet] ]]
for k in "${!port[@]}"; do :; done       # keys (order is unspecified: sort if you need determinism)
sorted=$(printf '%s\n' "${!port[@]}" | sort | paste -sd,)
[[ $sorted == http,https,ssh ]]
echo "arrays ok"
```

| Concept | Technical explanation |
|---|---|
| `"${arr[@]}"` | Expands to **each element as a separate, intact word**. The only correct way to iterate or pass an array. `${arr[*]}` joins into one word. |
| Arrays for command lines | Build arguments in an array and run `"${args[@]}"`. This is how you avoid `eval` and quoting disasters when options are optional. |
| `mapfile -t` (`readarray`) | Reads lines into an array, stripping the newline. Faster and safer than `arr=($(cmd))`, which re-splits on spaces and globs. |
| `nullglob` | By default a pattern with no match stays literal (`*.log` the string), which makes `for f in *.log` process a file named `*.log`. `nullglob` fixes that. (`failglob` makes it an error.) |
| Sparse arrays | Indices need not be contiguous. `${!arr[@]}` lists the actual indices. |
| `declare -A` | Associative arrays need an explicit declaration. Iteration order is arbitrary. They are Bash 4+ only, so **macOS's default Bash 3.2 lacks them**. |
| Limits | Arrays are one-dimensional with string elements. Nested structures mean it is time for Python. |

### B4.4 Arithmetic

```bash
#!/usr/bin/env bash
# RUN
set -euo pipefail
a=7; b=2
[[ $((a / b)) == 3 ]]                    # integer division only
[[ $((a % b)) == 1 && $((a ** 2)) == 49 ]]
[[ $(( (a + b) * 2 )) == 18 ]]
(( a > b )) && big=yes                   # (( )) is a condition: true if non-zero result
[[ $big == yes ]]
(( a += 3 )); [[ $a == 10 ]]
[[ $((16#ff)) == 255 && $((2#1010)) == 10 ]]        # base conversion
[[ $(printf '%x' 255) == ff && $(printf '%03d' 7) == 007 ]]

# Floating point: use awk (or bc)
[[ $(awk -v a=10 -v b=3 'BEGIN { printf "%.2f", a / b }') == 3.33 ]]
pct() { awk -v u="$1" -v t="$2" 'BEGIN { printf "%.1f", 100 * u / t }'; }
[[ $(pct 91 100) == 91.0 ]]

# Pitfall: numbers with leading zeros are OCTAL
[[ $(( 10#08 + 1 )) == 9 ]]              # force base 10 (otherwise "08" is an error)
echo "arithmetic ok"
```

| Point | Technical explanation |
|---|---|
| `$(( ))` vs `(( ))` | `$(( ))` is an **expression that yields a value**. `(( ))` is a **command** whose exit status is 0 if the result is non-zero (a condition). Variables inside need no `$`. |
| Integers only | Bash has no floating point. Use `awk`, `bc` or Python. |
| Leading zeros | `08` and `09` are invalid octal. Dates and months parsed from text (`date +%m`) need `10#$month`. A frequent bug in date-based scripts. |
| 64-bit signed | Overflow wraps silently. Not a concern for counters, but matters for byte counts beyond 8 EiB (not realistic) and hashes. |

---

## B5. Control flow and functions

### B5.1 Conditions: `[[ ]]`, `[ ]`, `(( ))`

```bash
#!/usr/bin/env bash
# RUN
set -euo pipefail
cd "$(mktemp -d)"
touch file; mkdir dir; ln -s file link; echo data > data

# File tests
[[ -f file && -d dir && -e link && -L link && -s data && ! -s file ]]
[[ -r file && -w file && ! -x file ]]
[[ data -nt file || file -nt data || true ]]           # -nt / -ot: newer / older than

# String tests
s=hello
[[ -n $s && -z "" ]]
[[ $s == h* ]]                                         # unquoted right side: GLOB pattern
[[ $s != "h*" ]]                                       # quoted right side: LITERAL comparison
[[ $s =~ ^h(.)l ]] && [[ ${BASH_REMATCH[1]} == e ]]    # regex; captures in BASH_REMATCH
[[ apple < banana ]]                                   # < and > compare STRINGS (lexically)
[[ 10 < 9 ]]                                           # true as strings: "1" sorts before "9"
(( 10 > 9 ))                                           # numeric comparison: use (( )) or -gt

# Numeric tests
n=5
[[ $n -ge 1 && $n -le 10 ]]
(( n >= 1 && n <= 10 ))

# [ ] is the old POSIX 'test' command: it needs quoting
empty=""
[ -z "$empty" ]
( [ $empty = x ] ) 2>/dev/null && exit 1 || true       # unquoted: becomes [ = x ] -> "unary operator expected"
[[ $empty == x ]] || true                              # [[ ]] has no such problem

# -v tests whether a variable is SET (even if empty)
unset unsetvar; [[ ! -v unsetvar && -v empty ]]
echo "conditions ok"
```

| Form | Technical explanation |
|---|---|
| `[[ ... ]]` | Bash **keyword**, not a command. No word splitting or globbing of unquoted variables inside, supports `&&`, `\|\|`, `=~` regex, pattern matching with `==`. **Use it in Bash scripts.** |
| `[ ... ]` / `test` | A POSIX command (and a builtin). Needs quoting everywhere, and `-a`/`-o` are fragile. Use it only in `#!/bin/sh` scripts. |
| `(( ... ))` | Arithmetic evaluation as a condition. Numbers compare numerically, variables need no `$`. |
| `==` right side | Unquoted = pattern (`*`, `?`, `[...]`), quoted = literal text. Forgetting quotes when comparing to a variable holding special characters is a subtle bug: use `[[ $a == "$b" ]]`. |
| `=~` | Regex match (ERE). Put a complicated regex in a variable (`re='^[0-9]+$'; [[ $x =~ $re ]]`), unquoted on the right, to avoid quoting trouble. |
| `<` `>` inside `[[ ]]` | **String** comparison. Numbers need `-lt -gt` or `(( ))`. A common interview trap. |
| Common file tests | `-e` exists, `-f` regular file, `-d` directory, `-L` symlink, `-s` non-empty, `-r -w -x` permissions for **you**, `-nt -ot` newer/older, `-z -n` empty/non-empty string, `-v` variable set. |

### B5.2 `case`, loops and reading lines

```bash
#!/usr/bin/env bash
# RUN
set -euo pipefail
cd "$(mktemp -d)"

classify() {
  case $1 in
    start|restart) echo up ;;            # | separates alternatives
    stop)          echo down ;;
    [0-9]*)        echo number ;;        # glob patterns, not regex
    *.log|*.txt)   echo text ;;
    *)             echo unknown ;;       # default
  esac
}
[[ $(classify restart) == up && $(classify 42) == number ]]
[[ $(classify a.log) == text && $(classify zzz) == unknown ]]

# Loops
sum=0; for i in {1..5}; do sum=$((sum + i)); done;                 [[ $sum == 15 ]]
n=0;   for ((i = 0; i < 4; i++)); do n=$((n + i)); done;           [[ $n == 6 ]]
i=0;   while ((i < 3)); do i=$((i + 1)); done;                     [[ $i == 3 ]]
until [[ $i -le 0 ]]; do i=$((i - 1)); done;                       [[ $i == 0 ]]
for i in 1 2 3 4 5; do
  [[ $i == 2 ]] && continue                                        # skip to the next iteration
  [[ $i == 4 ]] && break                                           # leave the loop
  last=$i
done
[[ $last == 3 ]]

# Loop over FILES with a glob (never over $(ls))
touch "a b.txt" c.txt
shopt -s nullglob
seen=0
for f in *.txt; do [[ -f $f ]] && seen=$((seen + 1)); done
[[ $seen == 2 ]]

# Read a file line by line, exactly: IFS= keeps whitespace, -r keeps backslashes,
# "|| [[ -n $line ]]" handles a final line with no trailing newline
printf 'a b\n  c  \nlast-no-newline' > lines.txt
got=()
while IFS= read -r line || [[ -n $line ]]; do got+=("$line"); done < lines.txt
[[ ${#got[@]} == 3 && ${got[1]} == "  c  " && ${got[2]} == last-no-newline ]]

# Split a line into fields
IFS=: read -r user _ uid _ <<< "root:x:0:0:root:/root:/bin/bash"
[[ $user == root && $uid == 0 ]]

# Loop over words you control
for svc in nginx redis; do :; done

# select-free menu-less retry loop with a counter
attempt=0
until (( ++attempt >= 3 )); do :; done
[[ $attempt == 3 ]]
echo "loops ok"
```

| Construct | Technical explanation |
|---|---|
| `case` | Matches **glob patterns**, not regex. `;;` ends a branch, `;&` and `;;&` fall through (Bash 4). Cleaner than a long `if/elif` chain for option and keyword dispatch. |
| `for i in {1..5}` | Brace expansion happens **before** variables, so `{1..$n}` does not work. Use `for ((i=1; i<=n; i++))` or `seq`. |
| `for f in $(ls)` | **Wrong.** Splits on whitespace, mangles names, ignores errors. Use globs (`for f in *.txt`) or `find -print0` with `read -d ''`. |
| `nullglob` | Without it, an unmatched `*.txt` stays as the literal text `*.txt` and the loop runs once on a file that does not exist. Hence the `[[ -f $f ]]` guard or `nullglob`. |
| `while IFS= read -r line` | The canonical line reader. `IFS=` stops trimming leading and trailing whitespace, `-r` stops backslash processing. The `\|\| [[ -n $line ]]` clause handles a missing final newline. |
| `read -r a b c <<< "$line"` | Splits on `IFS`; the **last** variable receives the remainder of the line. |
| `break N`, `continue N` | Leave or skip multiple nested loop levels. |
| Speed | A `while read` loop is slow for big files because each iteration runs interpreted Bash. For more than about 10,000 lines use `awk`, `sed` or `grep`. |

### B5.3 Functions

```bash
#!/usr/bin/env bash
# RUN
set -euo pipefail

# 1. Results: exit status for yes/no, stdout for values
is_even() { (( $1 % 2 == 0 )); }
is_even 4
! is_even 5
square() { echo $(( $1 * $1 )); }
[[ $(square 7) == 49 ]]                                  # command substitution captures stdout (forks a subshell)

# 2. Returning several values: namerefs (Bash 4.3+) avoid subshells and parsing
split_kv() {
  local -n _key=$2 _val=$3                               # _key and _val are aliases for the caller's variables
  _key=${1%%=*}
  _val=${1#*=}
}
split_kv "name=alice=smith" key val
[[ $key == name && $val == alice=smith ]]

# 3. Arguments, arrays and defaults
sum_all() { local total=0 n; for n in "$@"; do total=$((total + n)); done; echo "$total"; }
nums=(1 2 3 4)
[[ $(sum_all "${nums[@]}") == 10 ]]
greet() { local name=${1:?name required}; echo "hi $name"; }
[[ $(greet bob) == "hi bob" ]]
( greet ) 2>/dev/null && exit 1 || true                  # missing argument: the subshell aborts

# 4. Scope: local protects the caller
counter=100
bump() { local counter=0; counter=$((counter + 1)); echo "$counter"; }
[[ $(bump) == 1 && $counter == 100 ]]

# 5. Recursion
fact() { local n=$1; if (( n <= 1 )); then echo 1; else echo $(( n * $(fact $((n - 1))) )); fi; }
[[ $(fact 5) == 120 ]]

# 6. Output of a function can be redirected like a command
logto() { echo "to stderr" >&2; }
[[ $(logto 2>&1) == "to stderr" ]]

# 7. Functions are exported with export -f (child bash processes can call them)
hello() { echo "hello from child"; }
export -f hello
[[ $(bash -c hello) == "hello from child" ]]
echo "functions ok"
```

| Concept | Technical explanation |
|---|---|
| Definition | `name() { ...; }`. Must be defined **before** it is called (the script runs top to bottom), which is why `main` is defined first and invoked last. |
| `return N` | A function's **exit status** (0 to 255). It is not a data channel. Use `echo`/`printf` for values and capture with `$(...)`, or a nameref. |
| `$(func)` | Runs the function in a **subshell**: variable changes inside are lost, and a failure's status is the substitution's status. When you need both a value and side effects, use a nameref or a global variable. |
| `local` | Declare every variable you set inside a function. Bash variables are **global by default**, so a missing `local` silently overwrites the caller's variable. |
| `local -n` | Nameref: a variable that refers to another variable by name. The clean way to return multiple values or modify a caller's array. |
| `"$@"` inside a function | The function's own arguments, separate from the script's. |
| `${1:?msg}` | Fail fast on a missing mandatory argument. |
| `export -f` | Makes a function available to child **bash** processes (used with `xargs -P`, `bash -c`). Beware of `BASH_FUNC_` injection in untrusted environments. |
| Style | Small functions with one job, a name that says what it does, and no hidden dependence on globals except documented configuration. |

---

## B6. Input, output and redirection

```bash
#!/usr/bin/env bash
# RUN
set -euo pipefail
cd "$(mktemp -d)"
both() { echo out; echo err >&2; }

# Basic redirection
both > o.txt 2> e.txt;                      [[ $(<o.txt) == out && $(<e.txt) == err ]]
both > all.txt 2>&1;                        [[ $(sort all.txt | paste -sd,) == err,out ]]     # stderr TO WHERE stdout goes
both &> both.txt;                           [[ $(wc -l < both.txt) == 2 ]]                    # Bash shorthand for > f 2>&1
both > /dev/null 2>&1                                                                          # discard everything

# ORDER MATTERS: redirections are processed left to right
both 2>&1 > o2.txt | grep -q err            # stderr -> pipe (current stdout), THEN stdout -> file
[[ $(<o2.txt) == out ]]
both > o3.txt 2>&1 | wc -l | grep -q '^0$'  # both went to the file, nothing to the pipe

# Append, and protection against accidental overwrite
echo 1 > f; echo 2 >> f;                    [[ $(wc -l < f) == 2 ]]
( set -o noclobber; echo x > f ) 2>/dev/null && exit 1 || true     # noclobber: > refuses to overwrite
echo x >| f                                                         # >| forces the overwrite

# Here-document (variables expand) and quoted here-document (everything literal)
name=world
cat > t1.txt <<EOF
hello $name
EOF
cat > t2.txt <<'EOF'
hello $name
EOF
[[ $(<t1.txt) == "hello world" && $(<t2.txt) == 'hello $name' ]]

# Here-string
read -r first second <<< "alpha beta"
[[ $first == alpha && $second == beta ]]

# Process substitution: a command's output as a file name
printf 'b\na\n' > unsorted1; printf 'a\nb\n' > unsorted2
diff <(sort unsorted1) <(sort unsorted2) > /dev/null

# Custom file descriptors
exec 3> fd3.log                              # open fd 3 for writing
echo "to fd 3" >&3
exec 3>&-                                    # close it
[[ $(<fd3.log) == "to fd 3" ]]

# Reading a whole small file into a variable
content=$(<o.txt)                            # no cat, no fork
[[ $content == out ]]

# The "ssh in a while-read loop eats stdin" bug: any command that reads stdin steals the loop's input
printf '1\n2\n3\n' > in
got=();  while read -r l; do got+=("$l"); cat > /dev/null; done < in;                [[ ${#got[@]} == 1 ]]
got=();  while read -r l; do got+=("$l"); cat > /dev/null < /dev/null; done < in;    [[ ${#got[@]} == 3 ]]

# printf vs echo
[[ $(printf '%s|%5s|%-5s|%05.1f' a b c 3.14159) == 'a|    b|c    |003.1' ]]
printf -v padded '%03d' 7;  [[ $padded == 007 ]]           # -v assigns to a variable (no subshell)
[[ $(printf '%q' 'a b$c') == 'a\ b\$c' ]]                  # shell-quote a value
echo "io ok"
```

| Concept | Technical explanation |
|---|---|
| `> f`, `>> f`, `< f` | Truncate-write, append, read. The **shell** opens the file before the command starts, which is why `sudo echo x > /etc/f` fails (the redirect runs as you) and why `cmd < f > f` truncates `f` before `cmd` reads it. |
| `2>&1` order | `a > f 2>&1` sends both to the file. `a 2>&1 > f` sends stderr to the **old** stdout (terminal or pipe) and only stdout to the file. Read redirections left to right: "make fd 2 a copy of whatever fd 1 is **now**". |
| `&>` / `&>>` | Bash shortcut for both streams. Not POSIX, so use `> f 2>&1` in `sh` scripts. |
| `noclobber` | Protects against accidental overwrites by `>`. `>\|` overrides. |
| Here-document | `<<EOF` expands variables and `$(...)`. `<<'EOF'` does **not**. `<<-EOF` strips leading **tabs** (not spaces), letting you indent heredocs inside functions. |
| Here-string | `<<< "text"` feeds a string to stdin, no `echo \| cmd` pipe and no subshell. |
| Process substitution | `<(cmd)` is a path to a pipe holding the command's output, `>(cmd)` a path whose input goes to the command. Lets tools that need file arguments (`diff`, `comm`, `paste`) work with pipelines. Not POSIX. |
| `exec N> file` | Opens a descriptor for the **rest of the script**. `exec > log 2>&1` redirects the whole script's output. `exec N>&-` closes. Used for locks (`exec {fd}>lockfile`) and logging. |
| `$(<file)` | Reads a file with no external process. |
| stdin theft | A command inside `while read ... done < file` that reads stdin (`ssh`, `cat`, `ffmpeg`) **consumes the rest of the file**. Give it its own stdin: `ssh -n`, or `< /dev/null`. A very common production bug. |
| `printf` over `echo` | `echo` behaves differently across shells (`-e`, `-n`, backslashes, a variable that starts with `-`). `printf '%s\n' "$x"` is predictable. Use `printf -v` to format into a variable without a subshell. |
| Streams discipline | **Results to stdout, diagnostics to stderr.** `log() { echo "$*" >&2; }`. |

---

## B7. Text processing inside scripts

```bash
#!/usr/bin/env bash
# RUN
set -euo pipefail
cd "$(mktemp -d)"

# 1. Parse a key=value config WITHOUT sourcing it (sourcing executes arbitrary code)
cat > app.conf <<'EOF'
# comment
name = web
port=8080

  mode = "fast mode"
EOF
declare -A cfg
while IFS='=' read -r key value; do
  key=${key//[[:space:]]/}                       # remove all whitespace from the key
  [[ -z $key || $key == \#* ]] && continue       # skip blanks and comments
  value=${value#"${value%%[![:space:]]*}"}       # trim leading whitespace
  value=${value%"${value##*[![:space:]]}"}       # trim trailing whitespace
  value=${value#\"}; value=${value%\"}           # strip surrounding double quotes
  cfg[$key]=$value
done < app.conf
[[ ${cfg[name]} == web && ${cfg[port]} == 8080 && ${cfg[mode]} == "fast mode" ]]

# 2. Simple CSV (no quoted commas!): read with IFS=,
printf 'name,cpu,mem\nweb1,70,512\ndb1,95,2048\n' > hosts.csv
hot=()
while IFS=, read -r name cpu mem; do
  [[ $name == name ]] && continue
  if (( cpu > 80 )); then hot+=("$name"); fi
done < hosts.csv
[[ ${hot[*]} == db1 ]]

# 3. Pass shell values into awk with -v (never splice them into the program text)
threshold=90
[[ $(awk -F, -v t="$threshold" 'NR > 1 && $2 + 0 > t { print $1 }' hosts.csv) == db1 ]]

# 4. File names with spaces and newlines: NUL-delimited
touch "a b.tmp" $'c\nd.tmp' e.keep
n=0
while IFS= read -r -d '' f; do n=$((n + 1)); done < <(find . -name '*.tmp' -print0)
[[ $n == 2 ]]

# 5. Escape a value for sed's replacement part, then edit in place with a backup
escape_sed_repl() { printf '%s' "$1" | sed -e 's/[\/&]/\\&/g'; }
new='a/b&c'
sed -i.bak "s/^port=.*/port=$(escape_sed_repl "$new")/" app.conf
grep -q '^port=a/b&c$' app.conf
[[ -f app.conf.bak ]]

# 6. A safer "set key=value": rewrite with awk to a temp file, keep the permissions, replace atomically
set_kv() {
  local file=$1 key=$2 value=$3 tmp
  tmp=$(mktemp "${file}.XXXXXX")
  awk -v k="$key" -v v="$value" '
    BEGIN { FS = OFS = "=" }
    $1 == k { $2 = v; found = 1 }
    { print }
    END { if (!found) print k, v }' "$file" > "$tmp"
  chmod --reference="$file" "$tmp"               # mktemp creates 0600: keep the original mode
  mv -- "$tmp" "$file"                           # rename is atomic on one filesystem
}
chmod 640 app.conf
set_kv app.conf port 9090
set_kv app.conf newkey x
grep -q '^port=9090$' app.conf && grep -q '^newkey=x$' app.conf
[[ $(stat -c %a app.conf) == 640 ]]

# 7. Count and group with an associative array (fast, no subprocesses)
declare -A seen
for w in a b a c a b; do seen[$w]=$(( ${seen[$w]:-0} + 1 )); done
[[ ${seen[a]} == 3 && ${seen[b]} == 2 && ${seen[c]} == 1 ]]
echo "text processing ok"
```

```bash
# JSON and YAML: use real parsers (jq / yq), not grep and sed
curl -fsS https://api.example.com/items | jq -r '.items[] | select(.status == "failed") | .id'
jq -n --arg host "$HOSTNAME" --argjson n "$count" '{host: $host, failures: $n}'     # build JSON safely
yq -r '.spec.replicas' deployment.yaml
```

| Technique | Technical explanation |
|---|---|
| Never `source` untrusted config | `source file` executes whatever is in it (`$(rm -rf ...)`). Parse key/value pairs yourself, or use a restricted format. |
| Parameter-expansion trimming | `${value%%[![:space:]]*}` isolates the leading whitespace, which `${value#...}` then removes. Pure Bash, no `sed`, no forks. |
| `[[ ... ]] && continue` | A compact guard clause inside loops. Fine under `set -e`: the failing left side of `&&` is exempt. |
| Simple CSV only | `IFS=,` splitting breaks on quoted commas and embedded newlines. For real CSV use Python, `csvkit` or `awk` with a proper parser. |
| `awk -v` | Passes the value as data. Splicing `"$x"` into program text is injection (and quoting) waiting to happen. Note `awk -v` interprets backslash escapes in the value. Use `ENVIRON["X"]` for exact bytes. |
| `-print0` + `read -d ''` | The only fully safe way to iterate over arbitrary file names. |
| sed replacement escaping | `/`, `&` and `\` are special in a replacement. Escape them, or use awk. |
| Temp file + `mv` | **Atomic replacement**: readers see the old or the new file, never a half-written one. `mktemp` creates `0600`, so restore the mode (`chmod --reference`, GNU) and owner if they matter. Create the temp file **in the same directory** (same filesystem) so `mv` is a rename. |
| `sed -i` | Writes a temp file and renames, so it breaks hard links, changes inodes and may change ownership. Fine for most files, careful for system files that others hold open. |
| Associative array counters | `${seen[$w]:-0}` supplies the default for a missing key, so there is no `unset` error under `set -u`. |

---

## B8. The production script template

We now assemble everything into one real tool, `diskwatch.sh`: it reports filesystems above a threshold, supports options, JSON output, an optional webhook with retries, locking against overlapping runs, cleanup, documented exit codes, and test hooks. Read it top to bottom, then study the component table.

### B8.1 Evolution: from one-liner to tool

```bash
# Stage 1: the one-liner (an ad hoc command)
df -P | awk 'NR > 1 && $5 + 0 > 80 { print $6, $5 }'

# Stage 2: a script with strict mode and a parameter
#!/usr/bin/env bash
set -euo pipefail
threshold=${1:-80}
df -P | awk -v t="$threshold" 'NR > 1 && $5 + 0 > t { print $6, $5 }'

# Stage 3: input validation, functions, usage, exit codes   <- next, then
# Stage 4: logging, traps, locking, retries, dry runs, testability   <- the full script below
```

### B8.2 The script

```bash
#!/usr/bin/env bash
# FILE: diskwatch.sh
#
# diskwatch.sh - report filesystems whose usage is above a threshold.
#
# Exit codes: 0 ok | 1 threshold exceeded | 2 usage error | 3 runtime error
# Environment: DF_CMD (df replacement, for tests), LOCK_FILE, RETRY_DELAY
set -Eeuo pipefail

readonly PROG=${0##*/}
readonly VERSION=1.0.0
readonly EX_OK=0 EX_ALERT=1 EX_USAGE=2 EX_FAIL=3

threshold=80
format=text
webhook=
verbose=0
declare -a excludes=()
df_cmd=${DF_CMD:-df}
lock_file=${LOCK_FILE:-${XDG_RUNTIME_DIR:-/tmp}/${PROG}.lock}
retry_delay=${RETRY_DELAY:-2}
df_output=
workdir=

usage() {
  cat <<EOF
Usage: $PROG [options]

Report filesystems whose usage is above a threshold.

Options:
  -t PERCENT   usage threshold, 1-100 (default: $threshold)
  -x MOUNT     exclude a mount point (repeatable)
  -j           JSON output
  -w URL       POST the JSON report to a webhook when over threshold
  -v           verbose logging (stderr)
  -V           print the version and exit
  -h           show this help

Exit codes: 0 ok, 1 over threshold, 2 usage error, 3 runtime error
EOF
}

log() {
  local level=$1
  shift
  TZ=UTC printf '%(%Y-%m-%dT%H:%M:%SZ)T %s %s: %s\n' -1 "$level" "$PROG" "$*" >&2
}
debug() { if ((verbose)); then log DEBUG "$@"; fi; }
die() {
  local code=$1
  shift
  log ERROR "$*"
  exit "$code"
}

cleanup() {
  if [[ -n $workdir && -d $workdir ]]; then
    rm -rf -- "$workdir"
  fi
}
trap cleanup EXIT
trap 'log ERROR "unexpected failure at line $LINENO (exit $?)"' ERR

require_cmd() {
  command -v "$1" > /dev/null 2>&1 || die "$EX_FAIL" "required command not found: $1"
}

json_escape() {
  local s=$1
  s=${s//\\/\\\\}
  s=${s//\"/\\\"}
  printf '%s' "$s"
}

retry() {
  local attempts=$1 delay=$2 i
  shift 2
  for ((i = 1; i <= attempts; i++)); do
    if "$@"; then
      return 0
    fi
    debug "attempt $i/$attempts failed: $*"
    if ((i < attempts)); then sleep "$delay"; fi
  done
  return 1
}

is_excluded() {
  local mount=$1 ex
  for ex in "${excludes[@]}"; do
    [[ $mount == "$ex" ]] && return 0
  done
  return 1
}

parse_args() {
  local opt
  while getopts ':t:x:jw:vVh' opt; do
    case $opt in
      t) threshold=$OPTARG ;;
      x) excludes+=("$OPTARG") ;;
      j) format=json ;;
      w) webhook=$OPTARG ;;
      v) verbose=1 ;;
      V) echo "$PROG $VERSION"; exit "$EX_OK" ;;
      h) usage; exit "$EX_OK" ;;
      :) usage >&2; die "$EX_USAGE" "option -$OPTARG requires an argument" ;;
      *) usage >&2; die "$EX_USAGE" "unknown option -$OPTARG" ;;
    esac
  done
  shift $((OPTIND - 1))
  (($# == 0)) || die "$EX_USAGE" "unexpected argument: $1"
  if ! [[ $threshold =~ ^[0-9]+$ ]] || ((10#$threshold < 1 || 10#$threshold > 100)); then
    die "$EX_USAGE" "threshold must be an integer from 1 to 100 (got '$threshold')"
  fi
  threshold=$((10#$threshold))
}

collect_offenders() {
  local fs pct mount
  while read -r fs _ _ _ pct mount; do
    [[ $fs == Filesystem ]] && continue
    pct=${pct%\%}
    [[ $pct =~ ^[0-9]+$ ]] || continue
    if is_excluded "$mount"; then
      debug "excluded: $mount"
      continue
    fi
    if ((pct > threshold)); then
      printf '%s\t%s\t%s\n' "$pct" "$mount" "$fs"
    fi
  done <<< "$df_output"
}

render_text() {
  local line pct mount fs
  for line in "$@"; do
    IFS=$'\t' read -r pct mount fs <<< "$line"
    printf '%3d%%  %-24s %s\n' "$pct" "$mount" "$fs"
  done
}

render_json() {
  local line pct mount fs sep=
  printf '{"threshold":%d,"offenders":[' "$threshold"
  for line in "$@"; do
    IFS=$'\t' read -r pct mount fs <<< "$line"
    printf '%s{"mount":"%s","used_percent":%d,"device":"%s"}' \
      "$sep" "$(json_escape "$mount")" "$pct" "$(json_escape "$fs")"
    sep=,
  done
  printf ']}\n'
}

send_webhook() {
  retry 3 "$retry_delay" curl -fsS --max-time 5 -X POST \
    -H 'Content-Type: application/json' --data-binary "@$1" "$webhook"
}

main() {
  parse_args "$@"
  require_cmd "$df_cmd"
  require_cmd flock
  workdir=$(mktemp -d)

  exec {lock_fd}> "$lock_file"
  flock -n "$lock_fd" || die "$EX_FAIL" "another instance is running (lock: $lock_file)"

  debug "threshold=$threshold format=$format excludes=${excludes[*]:-none}"
  df_output=$("$df_cmd" -P -x tmpfs -x devtmpfs -x squashfs -x overlay) \
    || die "$EX_FAIL" "df failed"

  local -a offenders=()
  mapfile -t offenders < <(collect_offenders)

  if ((${#offenders[@]} == 0)); then
    [[ $format == text ]] && echo "ok: no filesystem above ${threshold}%"
    return 0
  fi

  if [[ $format == json ]]; then
    render_json "${offenders[@]}"
  else
    render_text "${offenders[@]}"
  fi

  if [[ -n $webhook ]]; then
    require_cmd curl
    render_json "${offenders[@]}" > "$workdir/payload.json"
    send_webhook "$workdir/payload.json" || log WARN "webhook delivery failed (continuing)"
  fi
  exit "$EX_ALERT"
}

if [[ ${BASH_SOURCE[0]} == "$0" ]]; then
  main "$@"
fi
```

### B8.3 The test harness (fake `df`, fake `curl`, sourcing for unit tests)

```bash
#!/usr/bin/env bash
# RUN
set -euo pipefail
script=$PWD/diskwatch.sh
work=$(mktemp -d); trap 'rm -rf "$work"' EXIT
cd "$work"

# Fakes: a df that prints fixed numbers, and a curl that records what it was called with
cat > fake-df <<'EOF'
#!/usr/bin/env bash
cat <<'OUT'
Filesystem 1024-blocks Used Available Capacity Mounted on
/dev/sda1 100000 91000 9000 91% /
/dev/sdb1 100000 50000 50000 50% /data
/dev/sdc1 100000 85000 15000 85% /var/lib/docker
OUT
EOF
printf '#!/usr/bin/env bash\nexit 1\n' > bad-df
mkdir bin
cat > bin/curl <<'EOF'
#!/usr/bin/env bash
printf '%s\n' "$@" > "$CURL_LOG"
for a in "$@"; do [[ $a == @* ]] && cp "${a#@}" "$CURL_LOG.payload"; done
exit "${CURL_RC:-0}"
EOF
chmod +x fake-df bad-df bin/curl
export DF_CMD=$work/fake-df LOCK_FILE=$work/lock RETRY_DELAY=0

pass() { printf 'ok   %s\n' "$1"; }

# 1. Over threshold: exit 1, both offenders listed, and NO spurious "unexpected failure" from the ERR trap
rc=0; out=$("$script" 2> err.txt) || rc=$?
[[ $rc == 1 && $(wc -l <<< "$out") == 2 && $out == *'/var/lib/docker'* && ! -s err.txt ]]; pass "over threshold -> exit 1"

# 2. Exclusion
rc=0; out=$("$script" -x /var/lib/docker 2> /dev/null) || rc=$?
[[ $rc == 1 && $(wc -l <<< "$out") == 1 && $out != *docker* ]]; pass "exclusion"

# 3. Nothing over threshold: exit 0
rc=0; out=$("$script" -t 95 2> /dev/null) || rc=$?
[[ $rc == 0 && $out == 'ok: no filesystem above 95%' ]]; pass "below threshold -> exit 0"

# 4. JSON output is exact
rc=0; out=$("$script" -j -t 90 2> /dev/null) || rc=$?
[[ $rc == 1 && $out == '{"threshold":90,"offenders":[{"mount":"/","used_percent":91,"device":"/dev/sda1"}]}' ]]; pass "json"

# 5. Usage errors all return 2; help returns 0 and prints to stdout
for bad in "-t abc" "-t 0" "-t 101" "-z" "-t" "extra"; do
  rc=0; "$script" $bad > /dev/null 2>&1 || rc=$?
  [[ $rc == 2 ]] || { echo "FAIL: '$bad' gave $rc"; exit 1; }
done; pass "usage errors -> exit 2"
[[ $("$script" -h) == Usage:* ]]; pass "help"
[[ $("$script" -V) == "diskwatch.sh 1.0.0" ]]; pass "version"

# 6. df failure -> exit 3
rc=0; DF_CMD=$work/bad-df "$script" > /dev/null 2>&1 || rc=$?
[[ $rc == 3 ]]; pass "df failure -> exit 3"

# 7. Overlapping run is refused while another instance holds the lock
flock "$LOCK_FILE" sleep 1 &
holder=$!
sleep 0.3
rc=0; "$script" > /dev/null 2> err.txt || rc=$?
[[ $rc == 3 && $(< err.txt) == *'another instance'* ]]; pass "lock prevents overlap"
wait "$holder"                      # let the holder finish: killing flock would leave its child holding the lock

# 8. Webhook: called with the JSON payload; a failing webhook is logged but not fatal
export CURL_LOG=$work/curl.log
rc=0; PATH=$work/bin:$PATH "$script" -w http://hook.example/x > /dev/null 2>&1 || rc=$?
[[ $rc == 1 && $(< curl.log) == *http://hook.example/x* && $(< curl.log.payload) == *'"offenders"'* ]]; pass "webhook payload"
rc=0; CURL_RC=22 PATH=$work/bin:$PATH "$script" -w http://hook.example/x > /dev/null 2> err.txt || rc=$?
[[ $rc == 1 && $(< err.txt) == *'webhook delivery failed'* ]]; pass "webhook failure is non-fatal"

# 9. Unit tests by sourcing (the BASH_SOURCE guard keeps main from running)
(
  source "$script"
  [[ $(json_escape 'a"b\c') == 'a\"b\\c' ]]
  excludes=(/x /y)
  is_excluded /x
  ! is_excluded /z
  n=0; flaky() { n=$((n + 1)); ((n >= 3)); }
  retry 5 0 flaky
  [[ $n == 3 ]]
  ! retry 2 0 false
)
pass "unit tests by sourcing"

bash -n "$script"; pass "bash -n syntax check"
echo "diskwatch tests ok"
```

### B8.4 Every component explained

| Component | Technical explanation |
|---|---|
| **Header comment** | Name, purpose, **exit-code contract** and environment variables. This is the script's public interface. |
| `set -Eeuo pipefail` | Strict mode (section B3.2). `-E` lets the `ERR` trap fire inside functions. |
| `readonly PROG`, `EX_*` | Constants: no magic numbers. `${0##*/}` is the script's base name without forking `basename`. |
| Configuration variables | Defaults declared once at the top. `${DF_CMD:-df}` is a **test seam**: tests replace `df` with a fake without editing the script. |
| `usage()` with a heredoc | Self-documenting. Printed to **stdout** for `-h` (exit 0) and to **stderr** after a usage error. Interpolates the real default threshold, so help never lies. |
| `log()` | One place that formats messages. `printf '%(...)T' -1` is a **builtin** timestamp (no `date` fork). Goes to **stderr**, so stdout stays clean for results. |
| `debug()`, `die()` | `die CODE message` logs and exits with a chosen code. `if ((verbose))` instead of `((verbose)) && ...` avoids a non-zero status leaking out under `set -e`. |
| `cleanup()` + `trap ... EXIT` | Runs on **every** exit path (normal, `die`, error, signal) and deletes the private temp directory. It must **never fail itself**: with `set -E`, a non-zero return from the cleanup function would fire the `ERR` trap and print a bogus "unexpected failure". It does not need to return the status, because the script's exit status is preserved when an `EXIT` trap does not call `exit`. |
| `trap '...' ERR` | Reports the failing line (`$LINENO`) for unexpected errors. Single quotes make `$LINENO` and `$?` expand when the trap **fires**, not when it is defined. |
| `require_cmd` | Fail early with a clear message if a dependency is missing, rather than halfway through. `command -v` is the portable check. |
| `json_escape` | Pure-Bash escaping of `\` and `"` for JSON strings. (Real code with arbitrary data should use `jq`, and note control characters need escaping too. Here mount and device names are the only inputs.) |
| `retry` | Generic retry wrapper: `retry 3 2 cmd args...`. `"$@"` runs any command, `if "$@"` makes the failure part of a condition (so `set -e` does not abort), and the last attempt does not sleep. |
| `is_excluded` | A loop over an array, returning status 0/1: a predicate you use in an `if`. |
| `parse_args` / `getopts` | `getopts ':t:x:jw:vVh'`: the leading `:` selects **silent mode** (you handle errors), `t:` means "option takes an argument". `OPTARG` holds the value, `:` is the "missing argument" case and `*` (shown as `?` in the manual) the unknown option. `shift $((OPTIND - 1))` removes the parsed options. `-V` prints the version (and uses the `VERSION` constant). `getopts` supports **short options only**. |
| Input validation | Regex test for digits, a range check with `10#` (forces base 10 so `08` is not octal), and then normalisation. An `if ! ... \|\| ...; then die` block is used instead of `A && B \|\| die`, because `A && B \|\| C` is not if/else (ShellCheck SC2015). **Validate and normalise at the boundary.** |
| `collect_offenders` | `read -r fs _ _ _ pct mount` splits each `df -P` line into fields and discards the three unused ones into `_` (so ShellCheck sees no unused variables). The last variable keeps any spaces in the mount point. `<<< "$df_output"` feeds a variable to the loop **in the current shell** (no pipe, so no subshell). Emits tab-separated records on stdout. |
| `-P` flag of df | POSIX output format: one line per filesystem, **no wrapping** of long device names. Always use `df -P` when parsing. |
| `render_text` / `render_json` | Presentation is separate from data collection. Records are passed as arguments (`"$@"`), so an empty list is simply a loop that does not run. |
| `send_webhook` | `--data-binary @file` sends a file's bytes exactly. `-fsS` makes curl fail on HTTP errors but still print errors. `--max-time` bounds the call. **Every network call has a timeout.** |
| `main()` | Orchestration only. Defined **before** it is called, invoked at the bottom. |
| `exec {lock_fd}> "$lock_file"` + `flock -n` | Opens a lock file on an auto-assigned descriptor and takes a **non-blocking exclusive lock**. A second instance fails at once instead of piling up. The kernel releases the lock when the process exits, even after `kill -9`, so there are no stale locks. (PID files, in contrast, can go stale.) |
| `df_output=$(...) \|\| die` | Capture first, then process. A failure of `df` is detected (a pipeline into `while` would hide it). |
| `mapfile -t offenders < <(...)` | Collect records into an array, then decide what to do. Counting `${#offenders[@]}` is clearer than testing output emptiness. |
| `[[ $format == text ]] && echo ...` then `return 0` | A guard whose failure is harmless because it is not the last statement. |
| `exit "$EX_ALERT"` | **`main` ends with `exit`, not `return`**, for the alert code. Returning 1 from `main` would trip the `ERR` trap and print a misleading "unexpected failure". Also, never call `main "$@" \|\| ...`: in a `\|\|` context `set -e` and the `ERR` trap are disabled for everything inside. |
| `if [[ ${BASH_SOURCE[0]} == "$0" ]]` | The "main guard": runs `main` only when executed, not when `source`d. That is what makes the unit tests in step 9 possible. |
| Test harness | Fake commands, exit-code assertions, exact-output assertions, a lock-contention test, a webhook test, and unit tests by sourcing. This is how Bash gets tested without frameworks. |

### B8.5 Production deployment notes

| Topic | Practice |
|---|---|
| Run it | `systemd` timer (preferred: logs in the journal, `Persistent=`, `RandomizedDelaySec`) or cron with `flock`. |
| Where the lock lives | `/run/<name>.lock` (tmpfs, cleared at boot) for root services, `$XDG_RUNTIME_DIR` for users. A world-writable `/tmp` path invites symlink attacks and denial of service. |
| Environment in cron | Set `PATH` and use absolute paths. Do not rely on your login profile. |
| Output handling | stdout for results (mail, pipes), stderr for logs. Under systemd both land in the journal. |
| Packaging | Install through the package manager or config management with a version, never "copy it by hand". |
| Observability | Exit code plus a metric (node_exporter's textfile collector: write `*.prom` files atomically) so Prometheus can alert. |

---

## B9. Real SRE scripts

Each example is a pattern you will reuse: a **watchdog** with flap protection, **certificate expiry** checks, **backups with rotation and verification**, **bounded parallelism**, **safe pruning** with dry-run, **audits** of system files, and **waiting for a port** properly.

### B9.1 Service watchdog: restart only after N consecutive failures

```bash
#!/usr/bin/env bash
# RUN
set -euo pipefail

# Dependencies (check and restart commands) are passed in, so this is testable and reusable.
watchdog() {
  local max_fail=$1 iterations=$2 interval=$3 check=$4 restart=$5
  local fails=0 i
  for ((i = 0; i < iterations; i++)); do
    if "$check"; then
      fails=0                                   # any success resets the counter
    else
      fails=$((fails + 1))
      echo "check failed ($fails/$max_fail)"
      if ((fails >= max_fail)); then
        echo "restarting"
        "$restart"
        fails=0
      fi
    fi
    sleep "$interval"
  done
}

# Fake world: healthy? 0=no 1=yes   F F ok F F F  => exactly one restart (after the 3rd consecutive failure)
pattern=(0 0 1 0 0 0)
idx=0
restarts=0
check()   { local r=${pattern[idx]}; idx=$((idx + 1)); ((r == 1)); }
restart() { restarts=$((restarts + 1)); }

out=$(watchdog 3 6 0 check restart)
[[ $restarts == 0 ]]                              # $(...) ran in a subshell: variable changes are lost!
idx=0; restarts=0
watchdog 3 6 0 check restart > watchdog.log
[[ $restarts == 1 ]]
grep -c 'check failed' watchdog.log | grep -qx 5
rm -f watchdog.log
echo "watchdog ok"
```

| Part | Technical explanation |
|---|---|
| Consecutive-failure threshold | Restarting on the first failed check causes **flapping** (restart storms from one dropped request). Count consecutive failures and reset on success. |
| Dependencies as arguments | `check` and `restart` are function names passed in: production passes `systemctl is-active` and `systemctl restart`, tests pass fakes. This is **dependency injection** in Bash. |
| `"$check"` in `if` | The command's failure is a condition, not an error (`set -e` does not fire). |
| Subshell gotcha shown in the test | `out=$(watchdog ...)` ran in a subshell, so `restarts` stayed `0`. When you need the function's side effects, call it directly and redirect its output. |
| In production | Prefer **systemd** (`Restart=on-failure`, `WatchdogSec=`) over hand-written watchdog loops. Know the script version, but recommend the platform feature. |

### B9.2 Certificate expiry check

```bash
#!/usr/bin/env bash
# RUN
set -euo pipefail
cd "$(mktemp -d)"
openssl req -x509 -newkey rsa:2048 -nodes -keyout key.pem -out cert.pem -days 10 -subj '/CN=test.local' 2> /dev/null

days_left() {                                      # days until the certificate in file $1 expires
  local end end_epoch now
  end=$(openssl x509 -in "$1" -noout -enddate | cut -d= -f2)
  end_epoch=$(date -d "$end" +%s)                  # GNU date parses "Oct 10 12:00:00 2025 GMT"
  now=$(date +%s)
  echo $(((end_epoch - now) / 86400))
}

check_cert() {                                     # OK or EXPIRING, using openssl's own -checkend
  local file=$1 warn_days=$2
  if openssl x509 -in "$file" -noout -checkend $((warn_days * 86400)) > /dev/null; then
    echo OK
  else
    echo EXPIRING
  fi
}

d=$(days_left cert.pem)
((d >= 9 && d <= 10))
[[ $(check_cert cert.pem 5) == OK ]]               # expires in ~10 days: fine with a 5-day warning
[[ $(check_cert cert.pem 30) == EXPIRING ]]        # but not with a 30-day warning
echo "cert checks ok"
```

```bash
# Against a live endpoint (needs network; reference only)
echo | openssl s_client -connect "$host:443" -servername "$host" 2> /dev/null \
  | openssl x509 -noout -checkend $((14 * 86400)) || echo "certificate for $host expires within 14 days"
```

| Part | Technical explanation |
|---|---|
| `openssl x509 -checkend N` | Exit status 0 if the certificate is **still valid N seconds from now**. The simplest non-interactive expiry check, ideal for monitoring and CI. |
| `-servername` | Sends **SNI**. Without it a multi-site server returns its default certificate, so you check the wrong one. |
| `date -d` | GNU-specific date parsing (not on macOS/BSD, where you use `date -j -f`). Document the dependency. |
| Epoch arithmetic | Convert dates to seconds, subtract, divide. Never compare date strings. |
| Local generated cert | Makes the test self-contained and offline. |
| Production | Check **every** certificate (load balancers, internal CAs, mTLS), alert at 30, 14 and 7 days, and automate renewal (`certbot`, ACME). A certificate expiry outage is one of the most common avoidable incidents. |

### B9.3 Backup with checksum, atomic publish and rotation

```bash
#!/usr/bin/env bash
# RUN
set -euo pipefail
work=$(mktemp -d); trap 'rm -rf "$work"' EXIT
src=$work/data; dest=$work/backups
mkdir -p "$src" "$dest"
echo hello > "$src/a.txt"

backup() {
  local src=$1 dest=$2 keep=$3 stamp name tmp
  stamp=$(date +%Y%m%d-%H%M%S-%N)                  # %N (nanoseconds, GNU) keeps names unique and sortable
  name=backup-$stamp.tar.gz
  tmp=$dest/.$name.partial
  tar -czf "$tmp" -C "$(dirname "$src")" "$(basename "$src")"    # write to a hidden partial name
  mv -- "$tmp" "$dest/$name"                                      # publish atomically (same filesystem)
  (cd "$dest" && sha256sum "$name" > "$name.sha256")              # checksum next to the archive
  (cd "$dest" && sha256sum -c --quiet "$name.sha256")             # VERIFY right after writing

  # Rotation: keep only the newest $keep archives (names sort by time)
  local old
  while IFS= read -r old; do
    [[ -n $old ]] || continue
    rm -f -- "$dest/$old" "$dest/$old.sha256"
  done < <(find "$dest" -maxdepth 1 -name 'backup-*.tar.gz' -printf '%f\n' | sort -r | tail -n +$((keep + 1)))
  echo "$name"
}

for _ in 1 2 3; do backup "$src" "$dest" 2 > /dev/null; done
[[ $(find "$dest" -name 'backup-*.tar.gz' | wc -l) == 2 ]]        # rotation kept exactly 2
[[ $(find "$dest" -name '*.sha256' | wc -l) == 2 ]]
latest=$(find "$dest" -name 'backup-*.tar.gz' -printf '%f\n' | sort -r | head -1)
tar -tzf "$dest/$latest" | grep -qx 'data/a.txt'                 # contents are right
[[ -z $(find "$dest" -name '.*partial') ]]                       # no partial files left behind
echo "backup ok"
```

| Part | Technical explanation |
|---|---|
| Partial name then `mv` | A consumer (or a crash) never sees a half-written archive under its real name. Interrupted runs leave only a hidden `.partial` that cleanup can remove. |
| `sha256sum` + `-c` right after | An unverified backup is a hope. Verify at write time, and again on restore tests. |
| `tar -C dir name` | Archives with **relative** paths, so the restore location is your choice and absolute-path attacks are avoided. |
| Sortable names | `YYYYMMDD-HHMMSS` sorts chronologically with a plain `sort`. Rotation by name is more reliable than by `mtime` (which a restore or copy can change). |
| `find -printf '%f\n'` | GNU `find` prints just the base name. Combined with `sort -r \| tail -n +N+1` it selects everything **after** the newest N. |
| Restore drills | A backup process also needs a **scheduled restore test**, retention rules that match the policy, off-host copies (the 3-2-1 rule), and encryption for sensitive data. |

### B9.4 Concurrency: background jobs, `wait -n`, `xargs -P`

```bash
#!/usr/bin/env bash
# RUN
set -euo pipefail
cd "$(mktemp -d)"

# (a) Fan out, then collect EACH job's exit status with wait <pid>
check_host() { [[ $1 != bad* ]]; }
hosts=(web1 bad1 web2 bad2)
declare -A pid_of
failed=()
for h in "${hosts[@]}"; do
  check_host "$h" &
  pid_of[$h]=$!
done
for h in "${hosts[@]}"; do
  wait "${pid_of[$h]}" || failed+=("$h")
done
[[ ${failed[*]} == "bad1 bad2" ]]

# (b) A bounded pool: never more than max_jobs running at once (wait -n needs Bash 4.3+)
max_jobs=3
work_item() { sleep 0.05; touch "done.$1"; }
for i in {1..10}; do
  while (($(jobs -rp | wc -l) >= max_jobs)); do wait -n || true; done
  work_item "$i" &
  (($(jobs -rp | wc -l) <= max_jobs))              # invariant: the cap is never exceeded
done
wait
[[ $(ls done.* | wc -l) == 10 ]]

# (c) xargs -P: parallel, and exit status 123 if ANY invocation failed
printf '%s\n' ok1 bad ok2 | xargs -P3 -I{} bash -c '[[ {} != bad ]]' && rc=0 || rc=$?
[[ $rc == 123 ]]
printf '%s\n' a b c d | xargs -P4 -I{} echo item-{} | sort | paste -sd, | grep -qx 'item-a,item-b,item-c,item-d'
echo "concurrency ok"
```

| Part | Technical explanation |
|---|---|
| `cmd &` and `$!` | Starts a background job and records its PID. The job runs in a **subshell**. |
| `wait PID` | Blocks until that job ends and returns **its exit status**. Plain `wait` (no PID) returns 0 regardless, losing failures. Collect per-PID statuses when failures matter. |
| `wait -n` (4.3+) | Waits for **any one** job to finish, which is the building block for a **worker pool** that refills as slots free up. |
| `jobs -rp` | PIDs of running jobs. Counting them enforces the concurrency cap. |
| `xargs -P N` | Simplest parallel fan-out: N concurrent invocations. Exit status **123** means at least one invocation exited 1 to 125, **124** that a command exited 255, **125** that one was killed by a signal. Use `-I{}` for per-item commands. |
| Output interleaving | Parallel jobs writing to the same stdout interleave **mid-line**. Have each job write to its own file or buffer (`out=$(cmd)` then print), or use `flock` around writes. |
| Limits | Do not start unbounded parallelism against a shared dependency (SSH fan-out to 1,000 hosts, API with rate limits). Pick N from the target's capacity. For serious orchestration use Ansible, `pdsh`, or GNU `parallel`. |

### B9.5 Safe pruning: dry-run by default, hard limits, no path accidents

```bash
#!/usr/bin/env bash
# RUN
set -euo pipefail
cd "$(mktemp -d)"
mkdir logs
touch -d '40 days ago' logs/old1.log logs/old2.log
touch logs/new.log

prune() {
  local dir=$1 days=$2 apply=${3:-0} max_delete=${4:-100} f
  [[ -d $dir ]] || { echo "no such directory: $dir" >&2; return 2; }
  [[ -n ${dir//\//} ]] || { echo "refusing to operate on /" >&2; return 2; }
  [[ $days =~ ^[0-9]+$ ]] || { echo "days must be a number" >&2; return 2; }

  local -a victims=()
  mapfile -d '' -t victims < <(find "$dir" -maxdepth 1 -type f -name '*.log' -mtime "+$days" -print0)
  if ((${#victims[@]} > max_delete)); then
    echo "refusing: ${#victims[@]} files exceed the limit of $max_delete" >&2
    return 3
  fi
  for f in "${victims[@]}"; do
    if ((apply)); then
      rm -- "$f"
      echo "deleted $f"
    else
      echo "would delete $f"
    fi
  done
}

out=$(prune logs 30)                                                  # DEFAULT is a dry run
[[ $(grep -c 'would delete' <<< "$out") == 2 && -e logs/old1.log ]]
out=$(prune logs 30 1)                                                # --apply
[[ $(grep -c deleted <<< "$out") == 2 && ! -e logs/old1.log && -e logs/new.log ]]
touch -d '40 days ago' logs/a.log logs/b.log
rc=0; prune logs 30 1 1 2> /dev/null || rc=$?                         # more than max_delete: refuse
[[ $rc == 3 && -e logs/a.log ]]
rc=0; prune / 30 1 2> /dev/null || rc=$?; [[ $rc == 2 ]]
rc=0; prune nonexistent 30 2> /dev/null || rc=$?; [[ $rc == 2 ]]
echo "prune ok"
```

| Safety feature | Technical explanation |
|---|---|
| **Dry run by default** | Destructive tools should require an explicit `--apply`. The output of the dry run is what a reviewer approves. |
| **Hard cap** (`max_delete`) | If a bug or a wrong path matches 10,000 files instead of 12, the script refuses. A circuit breaker for blast radius. |
| Validate the target | Directory exists, is not `/` (`${dir//\//}` is empty if the path is only slashes), and the age is numeric. An empty variable in `rm -rf "$dir/"*` is how people delete `/`. |
| `-print0` + `mapfile -d ''` | NUL-safe list of paths (Bash 4.4+). |
| `rm --` | `--` ends option parsing, so a file named `-rf` is a file, not an option. |
| `-maxdepth 1 -type f -name` | Narrow the match as much as possible. Never delete by a broad pattern. |
| Audit trail | Print every deletion (and send it to the log), so you can reconstruct what happened. |

### B9.6 Auditing system files with awk

```bash
#!/usr/bin/env bash
# RUN
set -euo pipefail
cd "$(mktemp -d)"
cat > passwd <<'EOF'
root:x:0:0:root:/root:/bin/bash
daemon:x:1:1:daemon:/usr/sbin:/usr/sbin/nologin
alice:x:1000:1000::/home/alice:/bin/bash
bob:x:1001:1001::/home/bob:/bin/zsh
svc:x:1002:1002::/home/svc:/usr/sbin/nologin
toor:x:0:0::/root:/bin/bash
EOF

# 1. Extra UID 0 accounts (a classic backdoor indicator)
[[ $(awk -F: '$3 == 0 && $1 != "root" { print $1 }' passwd) == toor ]]

# 2. Human users: UID >= 1000 with a real login shell
[[ $(awk -F: '$3 >= 1000 && $7 !~ /(nologin|false)$/ { print $1 }' passwd | paste -sd,) == alice,bob ]]

# 3. Duplicate UIDs
[[ $(awk -F: '{ c[$3]++ } END { for (u in c) if (c[u] > 1) print u }' passwd) == 0 ]]

# 4. Count users per shell, sorted
[[ $(awk -F: '{ s[$7]++ } END { for (k in s) print s[k], k }' passwd | sort -k1,1nr -k2 | awk 'NR == 1') == '3 /bin/bash' ]]
echo "audit ok"
```

```bash
# The same audits against the REAL files (read-only; some need root)
awk -F: '$3 == 0 && $1 != "root"' /etc/passwd
awk -F: '$2 == "" { print $1 }' /etc/shadow                     # accounts with EMPTY passwords (root)
find / -xdev -type f -perm -4000 2> /dev/null | sort            # setuid inventory; compare with a baseline
find / -xdev -type f -perm -0002 ! -type l 2> /dev/null         # world-writable files
getent passwd | awk -F: '$3 >= 1000 && $7 !~ /nologin|false/'   # includes LDAP/SSSD users
```

### B9.7 Waiting for a port correctly

```bash
#!/usr/bin/env bash
# RUN
set -euo pipefail

# Arguments are passed to bash -c as POSITIONAL parameters ($0, $1), never spliced into the command string
wait_for_port() {
  local host=$1 port=$2 timeout=${3:-30} start=$SECONDS
  until timeout 1 bash -c 'exec 3<>/dev/tcp/$0/$1' "$host" "$port" 2> /dev/null; do
    if ((SECONDS - start >= timeout)); then return 1; fi
    sleep 0.2
  done
}

! wait_for_port 127.0.0.1 1 1                       # nothing listens on port 1: times out after ~1 s

python3 -m http.server 18765 --bind 127.0.0.1 > /dev/null 2>&1 &
server=$!
trap 'kill "$server" 2> /dev/null || true' EXIT
wait_for_port 127.0.0.1 18765 10                    # the server needs a moment to start: we wait, not sleep blindly
echo "wait_for_port ok"
```

| Part | Technical explanation |
|---|---|
| `/dev/tcp/host/port` | A **Bash feature** (not a real file): opening it creates a TCP connection. A dependency-free port check. Exit status tells you whether the connect succeeded. |
| Poll with a deadline | `until check; do ...; done` with an overall timeout. **Never `sleep 30` and hope.** Readiness polling makes deploy scripts fast and reliable. |
| `timeout 1` | A connect to a black-holed address would otherwise hang for minutes. |
| `bash -c '...$0...' "$host" "$port"` | Passes host and port as **arguments**. Building the string `"exec 3<>/dev/tcp/$host/$port"` would allow injection if `$host` came from outside. |
| `SECONDS` | A Bash variable counting seconds since the shell started. Cheap elapsed-time tracking with no `date` fork. |
| Refused vs timeout | An instant failure means refused (nothing listening). A slow failure means filtered or unreachable. Print which one, for faster triage. |

### B9.8 A toolbox of SRE one-liners (reference)

```bash
# Who is using the most CPU or memory, right now
ps -eo pid,user,%cpu,%mem,etime,cmd --sort=-%cpu | head -6
# Top 10 IPs hitting nginx in the last 10000 lines
tail -n 10000 /var/log/nginx/access.log | awk '{print $1}' | sort | uniq -c | sort -rn | head
# Requests per minute (peak detection)
awk '{print substr($4, 2, 17)}' access.log | sort | uniq -c | sort -rn | head
# 95th percentile of request time (field 11), sorted approach
sort -n -k11,11 access.log | awk '{a[NR]=$11} END {print a[int(NR*0.95)]}'
# Files modified in the last 24 hours under /etc (config drift)
find /etc -type f -mtime -1 -printf '%TY-%Tm-%Td %TH:%TM  %u  %p\n' | sort
# Which processes hold deleted files open (disk not freed)
lsof +L1 | awk 'NR == 1 || $NF ~ /deleted/'
# Kill everything listening on a port (preview first!)
ss -tlnp 'sport = :8080' | awk -F'pid=' 'NR > 1 {split($2, a, ","); print a[1]}'
# Epoch to date and back
date -d @1760104536 -u; date -d '2025-10-10 13:55:36 UTC' +%s
# Check all hosts in a file for SSH reachability, 10 at a time
xargs -a hosts.txt -P10 -I{} sh -c 'ssh -o BatchMode=yes -o ConnectTimeout=3 {} true && echo "{} up" || echo "{} DOWN"'
# Tail a log and run a command on every ERROR line
tail -Fn0 app.log | grep --line-buffered ERROR | while read -r line; do logger -t app-watch "$line"; done
# Replace a string in every file under a directory (review with git diff / backup first)
grep -rl 'old.example.com' /etc/app | xargs -r sed -i.bak 's/old\.example\.com/new.example.com/g'
```

---

## B10. Advanced Bash

### B10.1 Signals, traps and graceful shutdown

```bash
#!/usr/bin/env bash
# RUN
set -euo pipefail
cd "$(mktemp -d)"

# Worker 1: handles TERM, but only AFTER the current foreground command (sleep 0.1) finishes
cat > worker1.sh <<'EOF'
#!/usr/bin/env bash
stop=0
trap 'stop=1' TERM INT
trap 'echo cleanup >> log.txt' EXIT
echo started >> log.txt
while ((!stop)); do sleep 0.1; done
echo graceful >> log.txt
EOF

# Worker 2: sleeps in the BACKGROUND and waits on it, so a signal interrupts `wait` immediately
cat > worker2.sh <<'EOF'
#!/usr/bin/env bash
trap 'kill "$child" 2>/dev/null; echo "got TERM" >> log2.txt; exit 0' TERM
sleep 30 &
child=$!
wait "$child"
EOF
chmod +x worker1.sh worker2.sh

./worker1.sh & pid=$!
sleep 0.5
kill -TERM "$pid"
wait "$pid"                                            # worker exits 0 after finishing its loop
[[ $(paste -sd, log.txt) == started,graceful,cleanup ]]

start=$SECONDS
./worker2.sh & pid=$!
sleep 0.5
kill -TERM "$pid"
wait "$pid"
[[ $(< log2.txt) == "got TERM" ]]
((SECONDS - start <= 2))                               # did NOT wait for the 30 s sleep
echo "signals ok"
```

| Concept | Technical explanation |
|---|---|
| `trap 'cmd' SIGNAL...` | Runs `cmd` when the signal arrives. Pseudo-signals: `EXIT` (every exit), `ERR` (command failed), `DEBUG` (before each command), `RETURN` (function return). `SIGKILL` and `SIGSTOP` **cannot** be trapped. |
| **When a trap runs** | Bash runs the handler **after the current foreground command finishes**. A `sleep 30` delays handling by 30 seconds. Using `sleep 30 & wait $!` makes `wait` interruptible, so the handler runs at once. |
| Keep handlers tiny | Set a flag and let the main loop exit (worker 1), or clean up and `exit` (worker 2). Complex logic in a handler is hard to reason about. |
| Forward signals to children | If your script is a wrapper (PID 1 in a container), forward `TERM` to the real process, or `exec` it so it **becomes** the process: `exec myserver "$@"`. Otherwise the child never gets SIGTERM and Kubernetes waits for the grace period then SIGKILLs. |
| Exit status after a signal | A process killed by signal N reports `128 + N`. A handler that calls `exit 0` reports success. |
| `trap - EXIT` | Removes a trap. Useful before intentionally re-executing. |
| Containers | Use `exec` for the final command in entrypoint scripts, and `tini` or `--init` for zombie reaping. |

### B10.2 Debugging, tracing and introspection

```bash
#!/usr/bin/env bash
# RUN
set -euo pipefail
cd "$(mktemp -d)"

# Send the xtrace output to its own file descriptor, with a useful prefix
exec {trace_fd}> trace.log
BASH_XTRACEFD=$trace_fd
PS4='+ ${BASH_SOURCE##*/}:${LINENO}: '
set -x
x=1
y=$((x + 1))
set +x
grep -q 'x=1' trace.log && grep -q 'y=2' trace.log

# Introspection variables
f() { echo "${FUNCNAME[0]} called from ${FUNCNAME[1]:-main} at line ${BASH_LINENO[0]}"; }
[[ $(f) == "f called from main at line "* ]]

# A stack trace helper for the ERR trap
trace() { local i; for ((i = 1; i < ${#FUNCNAME[@]}; i++)); do echo "  at ${FUNCNAME[i]} (line ${BASH_LINENO[i - 1]})"; done; }
outer() { inner; }
inner() { trace; }
[[ $(outer) == *"at inner"*"at outer"* ]]

# declare -p shows exactly how a variable is stored: great for debugging arrays and quoting
arr=("a b" c)
[[ $(declare -p arr) == 'declare -a arr=([0]="a b" [1]="c")' ]]
[[ ${arr[@]@Q} == "'a b' 'c'" ]]                       # @Q: quote for re-use as shell input (Bash 4.4+)
echo "debugging ok"
```

| Technique | Technical explanation |
|---|---|
| `set -x` / `bash -x` | Prints each command **after expansion**, prefixed with `PS4` (default `+ `). |
| `PS4` | Add file, line and function: `'+ ${BASH_SOURCE##*/}:${LINENO}: '`. Single-quoted so it expands at **trace time**. |
| `BASH_XTRACEFD` | Sends the trace to a separate descriptor, so it does not pollute stderr (and cannot be mistaken for program output). |
| `FUNCNAME`, `BASH_LINENO`, `BASH_SOURCE` | The call stack. Build a stack trace in an `ERR` trap. |
| `declare -p var` | Shows type and **exact value**, including hidden whitespace and array structure. The best "what is actually in this variable" tool. |
| `${var@Q}`, `printf '%q'` | Show a value as safely quoted shell input. |
| Other aids | `shellcheck` (static), `bashdb` (a debugger), `trap 'read -p "next?"' DEBUG` (step through, interactive only). |

### B10.3 Performance: avoid forks, avoid loops over big data

```bash
#!/usr/bin/env bash
# RUN
set -euo pipefail

path=/var/log/app/error.log.gz
us() { echo "${EPOCHREALTIME/./}"; }                  # microseconds since the epoch (Bash 5)

t0=$(us)
for ((i = 0; i < 300; i++)); do base=$(basename "$path"); done      # forks a process each time
t1=$(us)
for ((i = 0; i < 300; i++)); do base=${path##*/}; done              # builtin parameter expansion
t2=$(us)
external=$((t1 - t0)); builtin=$((t2 - t1))
[[ $base == error.log.gz ]]
((builtin * 5 < external))                                           # builtin is many times faster
echo "external=${external}us builtin=${builtin}us"

# Big files: one awk pass beats a Bash while-read loop
seq 1 20000 > nums.txt
t0=$(us); sum=0; while read -r n; do sum=$((sum + n)); done < nums.txt; t1=$(us)
t2=$(us); awk_sum=$(awk '{ s += $1 } END { print s }' nums.txt); t3=$(us)
[[ $sum == "$awk_sum" ]]
((t3 - t2 < t1 - t0))
rm nums.txt
echo "performance ok"
```

| Rule | Technical explanation |
|---|---|
| Each external command is a **fork + exec** | Roughly 1 ms each. In a loop of 100,000 items, that is minutes. Use parameter expansion, `[[ ]]`, `printf -v`, `mapfile` instead of `basename`, `expr`, `grep` in loops. |
| `$(cmd)` also forks | A command substitution runs a subshell. Capture with `printf -v` or nameref where it matters. |
| Do not process big files in a Bash loop | Bash loops are interpreted and slow. Use `awk`, `sed`, `grep`, `sort`, `join`, or move to Python. |
| `LC_ALL=C` | `LC_ALL=C sort`/`grep` skips Unicode collation and is much faster on large inputs (and deterministic). |
| Pipelines are parallel | Each stage is a process; use them freely. |
| Measure | `time`, `EPOCHREALTIME`, `bash -x`, `strace -c -f bash script.sh` (syscall counts), `perf`. |

### B10.4 More Bash features worth knowing

```bash
#!/usr/bin/env bash
# RUN
set -euo pipefail
cd "$(mktemp -d)"

# extglob: extended patterns (!(...), +(...), @(...))
shopt -s extglob
touch a.log b.txt c.log
files=(!(*.log))
[[ ${files[*]} == b.txt ]]

# globstar: ** matches recursively
shopt -s globstar nullglob
mkdir -p d/e; touch d/e/x.py d/y.py
py=(**/*.py)
[[ ${#py[@]} == 2 ]]

# lastpipe: the last pipeline stage runs in the CURRENT shell (non-interactive shells)
shopt -s lastpipe
count=0
printf 'a\nb\n' | while read -r _; do count=$((count + 1)); done
[[ $count == 2 ]]

# Namerefs, printf -v, and regex captures
declare -n ref=count; ref=10; [[ $count == 10 ]]
printf -v date_part '%(%Y)T' -1; [[ $date_part =~ ^20[0-9]{2}$ ]]
[[ "v1.24.3" =~ ^v([0-9]+)\.([0-9]+)\.([0-9]+)$ ]]
[[ ${BASH_REMATCH[1]} == 1 && ${BASH_REMATCH[2]} == 24 && ${BASH_REMATCH[3]} == 3 ]]

# Compare versions correctly: sort -V
newest=$(printf '%s\n' 1.9.0 1.10.0 1.2.0 | sort -V | tail -1)
[[ $newest == 1.10.0 ]]                                 # a string compare would say 1.9.0

# coproc: a background process you talk to over two pipes
coproc UP { awk '{ print toupper($0); fflush() }'; }
echo "hello" >&"${UP[1]}"
read -r reply <&"${UP[0]}"
[[ $reply == HELLO ]]
kill "$UP_PID" 2> /dev/null || true

# Here-doc with a function and command substitution inside
now() { echo fixed; }
cat <<EOF > out.txt
generated at $(now)
EOF
[[ $(< out.txt) == "generated at fixed" ]]
echo "features ok"
```

```bash
# Long options need a manual loop (getopts only handles short options)
while (($#)); do
  case $1 in
    -n|--name)    name=$2; shift 2 ;;
    --name=*)     name=${1#*=}; shift ;;
    -v|--verbose) verbose=1; shift ;;
    -h|--help)    usage; exit 0 ;;
    --)           shift; break ;;
    -*)           echo "unknown option: $1" >&2; exit 2 ;;
    *)            break ;;
  esac
done
# or use util-linux getopt(1) for GNU-style parsing: parsed=$(getopt -o n:vh -l name:,verbose,help -- "$@")
```

| Feature | Technical explanation |
|---|---|
| `extglob` | Patterns `!(x)`, `?(x)`, `*(x)`, `+(x)`, `@(x)`. Enabled with `shopt -s extglob` (before the line that uses it is **parsed**). |
| `globstar` | `**/*.py` searches subdirectories. Combined with `nullglob` for safe arrays. |
| `lastpipe` | Fixes the "variable lost in `cmd \| while read`" problem in scripts (job control is off). |
| `sort -V` | Version-aware sort (`1.9` < `1.10`). The right way to compare versions in Bash. |
| `coproc` | A background co-process with its own read/write descriptors. Rare, but powerful for talking to a persistent helper (`bc`, `sqlite3`, `psql`). Mind buffering: the helper must flush (`fflush()`). |
| Heredoc expansion | `$(...)` and variables expand in an unquoted heredoc. Use `<<'EOF'` for literal text. |
| `getopts` vs manual vs `getopt` | `getopts` (builtin, short options, portable), manual `while/case` loop (supports `--long` and `--name=value`), `getopt` (external, GNU-style, quoting subtleties). |

### B10.5 Portability: Bash vs POSIX `sh`

| Topic | Detail |
|---|---|
| Which shell is `/bin/sh`? | Debian and Ubuntu: **dash** (fast, minimal). RHEL: Bash in POSIX mode. **Alpine and BusyBox: `ash`**, and Alpine containers often have **no Bash at all**. macOS: Bash **3.2** (2007, no associative arrays or `mapfile`) and zsh as login shell. |
| Bashisms that break in `sh` | `[[ ]]`, arrays, `${var//a/b}`, `<(...)`, `&>`, `function f {`, `$'...'`, `source` (use `.`), `==` in `[ ]`, `local` (widely supported but not POSIX), `echo -e`. |
| Strategy | Choose deliberately. If Bash is available everywhere you deploy (install it in images), write **Bash** and say so in the shebang. For bootstrap or minimal images write **POSIX sh** and test with `dash` or `busybox sh`. Tools: `shellcheck --shell=sh`, `checkbashisms`. |
| GNU vs BSD tools | `sed -i`, `date -d`, `find -printf`, `readlink -f`, `stat -c`, `xargs -r`, `grep -P` are **GNU**. On macOS install coreutils (`gdate`, `gsed`) or avoid them. |
| Locale | Set `LC_ALL=C` when parsing command output that may be localised (`df`, `ls`, `date`). |

---

## B11. Quality, security, testing and delivery

### B11.1 ShellCheck: the linter you must run

```bash
shellcheck diskwatch.sh                         # static analysis, finds real bugs
shellcheck -x -S warning scripts/*.sh           # -x follow sourced files, -S minimum severity
shfmt -i 2 -ci -d scripts/                      # formatting check (diff); -w to write
bash -n script.sh                               # syntax only
```

| Code | Problem it catches |
|---|---|
| SC2086 | **Unquoted variable**: word splitting and globbing. The most common finding. |
| SC2046 | Unquoted command substitution. |
| SC2164 | `cd dir` without `|| exit`: continues in the wrong directory. |
| SC2155 | `local x=$(cmd)` masks the exit status of `cmd`. |
| SC2181 | Checking `$?` indirectly. Test the command directly: `if cmd; then`. |
| SC2162 | `read` without `-r`: backslashes are mangled. |
| SC2034 | Unused variable (typos). |
| SC2012 | Parsing `ls` output. Use globs or `find`. |
| SC2064 | Double-quoted `trap` string expands **now**, not when the trap fires. |
| SC2016 | Single quotes where you expected expansion (or vice versa). |
| SC2148 | Missing shebang. |

Run ShellCheck in the editor, in pre-commit, and in CI. Silence a finding only with a comment explaining why: `# shellcheck disable=SC2086 # intentional word splitting`.

> **About the examples in this guide:** `diskwatch.sh` is ShellCheck-clean at the default severity. The small teaching snippets deliberately contain patterns ShellCheck flags (unquoted `$@` to show re-splitting, `[[ 10 < 9 ]]` to show string comparison, unused loop variables) because that is what they demonstrate. Production code should not.

### B11.2 Security: scripts as an attack surface

```bash
#!/usr/bin/env bash
# RUN
set -euo pipefail
cd "$(mktemp -d)"

# 1. File names that look like options: "--" ends option parsing, "./*" prefixes the glob
touch -- -n keep.txt
[[ -e ./-n ]]
rm -- -n                                              # without "--", "rm -n" is an OPTION, not a file
[[ ! -e ./-n ]]
touch ./-v; set -- ./*; [[ $* == "./-v ./keep.txt" ]]  # "./*" keeps -v harmless; plain * could expand to an option

# 2. Never build commands from data: use arrays (no eval)
user_input='file with spaces; echo INJECTED'
args=(ls -- "$user_input")
out=$("${args[@]}" 2>&1 || true)
[[ $out != *INJECTED* || $out == *"No such file"* ]]    # the whole string is ONE argument; nothing is executed
unsafe="echo hello; echo INJECTED"
[[ $(eval "$unsafe") == $'hello\nINJECTED' ]]           # eval runs every part: this is the danger

# 3. Private temp files: mktemp, restrictive umask, cleanup in a trap
( umask 077; f=$(mktemp); [[ $(stat -c %a "$f") == 600 ]]; rm -f "$f" )

# 4. Validate input with an allow-list regex before using it
valid_hostname() { [[ $1 =~ ^[a-zA-Z0-9]([a-zA-Z0-9.-]{0,251}[a-zA-Z0-9])?$ ]]; }
valid_hostname web-1.example.com
! valid_hostname 'web;rm -rf /'
! valid_hostname '-oProxyCommand=evil'                # option-injection via a hostname that starts with "-"

# 5. Secrets: not in arguments (visible in ps and /proc/PID/cmdline). Use stdin, a file with mode 600, or the environment of one command
secret=s3cr3t
bash -c 'ps -o args= -p $$ | grep -q s3cr3t' -- "$secret" || true   # a secret in argv is exposed to every local user
[[ $(printf '%s' "$secret" | sha256sum | cut -c1-8) != "$secret" ]]
echo "security ok"
```

| Practice | Technical explanation |
|---|---|
| **Quote and use `--`** | `"$var"` everywhere, and `--` before user-controlled file names. A file named `-rf` or `--no-preserve-root` is a classic trick. Prefix globs with `./`. |
| **Never `eval` data** | `eval` re-parses its argument as code. Build commands as **arrays**. If you really need dynamic code, validate against an allow-list. |
| Allow-list validation | Define what is valid (regex) and reject everything else. Deny-lists miss cases. Reject values starting with `-` before passing them to commands that take options (`ssh`, `curl`, `git`). |
| `mktemp` + `umask 077` + `trap` cleanup | A predictable `/tmp/script.$$` is a **symlink-attack** target and a race. `mktemp` creates unpredictable, exclusive files. |
| Secrets | Never in command-line arguments or `set -x` output (disable tracing around them: `{ set +x; } 2>/dev/null`). Pass via stdin, environment for one command (`TOKEN=... cmd`), or a `0600` file. Do not echo them. |
| `PATH` and privileges | As root, set `PATH` explicitly at the top (`PATH=/usr/sbin:/usr/bin:/sbin:/bin`) or use absolute paths, so a writable directory early in `PATH` cannot hijack commands. Run with the least privilege: `sudo -u svc`, drop privileges, narrow `sudoers` rules (no wildcards, absolute paths). |
| `sudo` scripts | A script that sudoes to run `cmd "$arg"` with a wildcard rule may let users pass options (`sudo tar` with `--checkpoint-action`). Prefer fixed commands and validate arguments. Avoid scripts that are setuid (the kernel ignores setuid on scripts for good reason). |
| TOCTOU | Check-then-use races (`[[ -f $f ]] && cat "$f"` on a user-writable path). Use atomic operations (`mktemp`, `mv`, `ln -s` creation), and open the file once. |
| Supply chain | `curl \| bash` installs run unreviewed code with your privileges. Download, verify a checksum or signature, then run. Pin versions. |
| Auditing | Log who ran what (`logger -t script`), keep scripts in Git with review, and use `shellcheck` to catch injection patterns. |

### B11.3 Testing with Bats, and a minimal test pattern

```bash
# tests/diskwatch.bats  (Bats: Bash Automated Testing System)
setup() {
  TEST_DIR=$(mktemp -d)
  cat > "$TEST_DIR/fake-df" <<'EOF'
#!/usr/bin/env bash
printf '%s\n' 'Filesystem 1024-blocks Used Available Capacity Mounted on' \
                '/dev/sda1 100 91 9 91% /'
EOF
  chmod +x "$TEST_DIR/fake-df"
  export DF_CMD="$TEST_DIR/fake-df" LOCK_FILE="$TEST_DIR/lock"
}

teardown() { rm -rf "$TEST_DIR"; }

@test "exits 1 and lists the offender when over threshold" {
  run ./diskwatch.sh -t 80
  [ "$status" -eq 1 ]
  [[ "$output" == *"/dev/sda1"* ]]
}

@test "rejects a bad threshold with exit 2" {
  run ./diskwatch.sh -t abc
  [ "$status" -eq 2 ]
}

@test "json output is valid" {
  run ./diskwatch.sh -j
  echo "$output" | jq -e '.offenders | length == 1'
}
```

| Concept | Technical explanation |
|---|---|
| Bats | `@test` blocks, `run cmd` captures `$status` and `$output`, `setup`/`teardown` per test. Reports TAP output for CI. Alternatives: `shunit2`, `bash_unit`. |
| What to test | Exit codes, output, option parsing, error paths, idempotency, and dangerous behaviours (the dry run must delete nothing). |
| How to make it testable | `main` behind a source guard, dependencies injected through variables (`DF_CMD`), small pure functions. The B8.3 harness shows the same with no framework. |
| Integration tests | Run the script in a **container** or VM matching production (`docker run --rm -v "$PWD":/w ubuntu:24.04 bash /w/test.sh`) across the distributions you support. |

### B11.4 CI and delivery

```yaml
# .github/workflows/shell.yml
name: shell
on: [pull_request, push]
jobs:
  lint-test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: ShellCheck
        run: shellcheck -x -S warning scripts/*.sh
      - name: shfmt
        run: |
          curl -sSfLo shfmt https://github.com/mvdan/sh/releases/download/v3.8.0/shfmt_v3.8.0_linux_amd64
          chmod +x shfmt && ./shfmt -i 2 -ci -d scripts/
      - name: Bats
        run: |
          sudo apt-get update && sudo apt-get install -y bats jq
          bats tests/
```

| Practice | Why |
|---|---|
| Lint, format, test in CI | Quoting and portability bugs are caught before production. |
| `.gitattributes`: `*.sh text eol=lf` | Prevents CRLF corruption of scripts checked out on Windows. |
| Executable bit in Git | `git update-index --chmod=+x script.sh`. |
| Version and changelog | `readonly VERSION=...`, `--version`, tagged releases. |
| Deploy via packages or config management | Never "scp it and chmod". Ansible, a `.deb`/`.rpm`, or an image layer gives reproducibility and rollback. |
| Observe | Exit codes to the scheduler (systemd `OnFailure=`), a heartbeat metric (textfile collector) and structured logs. |

### B11.5 When to switch to Python

| Signal | Action |
|---|---|
| You parse JSON, YAML or CSV with quoting | Python (`json`, `csv`, `yaml.safe_load`) |
| You need HTTP calls with retries, pagination, auth | Python `requests` or the cloud SDK |
| You build data structures of data structures | Python |
| The script exceeds about 200 lines or needs unit tests with mocks | Python |
| You need concurrency beyond a simple job pool | Python (`asyncio`, `concurrent.futures`) |
| It is glue between commands, with files, processes, pipes | **Stay in Bash** |

---

# Part C: Interview preparation

## C1. Concept questions

### C1.1 Linux administration

| Question | Answer to give |
|---|---|
| What happens when you type `ls` and press Enter? | The shell parses the line, expands aliases/variables/globs, finds `ls` (alias, function, builtin, or via `$PATH`), forks a child, the child `exec`s the binary, the dynamic loader maps libraries, `ls` makes `openat`/`getdents`/`write` syscalls, writes to stdout (inherited fd 1), exits, and the parent `wait`s and sets `$?`. |
| Process vs thread? | A process has its own address space and resources. Threads share the address space and file descriptors of their process and have separate stacks and registers. In Linux both are "tasks" created by `clone()` with different sharing flags. |
| Explain the Linux boot process. | Firmware (UEFI) loads the bootloader (GRUB), which loads the kernel and initramfs. The kernel initialises hardware, mounts the root filesystem and starts PID 1 (`systemd`), which brings up targets and services. |
| What is a zombie process, and how do you remove it? | A finished process whose parent has not called `wait()`, so its exit status is still in the process table. It uses no CPU or memory beyond the entry. You cannot kill a zombie (it is dead). Fix the parent (make it reap children) or kill the parent, so `init` adopts and reaps them. |
| What is an orphan process? | A process whose parent exited. It is re-parented to PID 1 (or a subreaper) which reaps it. |
| What is load average, and how do you interpret it? | The exponentially-averaged number of tasks that are running, runnable, or in uninterruptible I/O wait over 1, 5 and 15 minutes. Compare with the number of CPUs. High load with low CPU use points to I/O wait (`D` state). |
| Hard link vs symbolic link? | A hard link is another directory entry for the **same inode** (same filesystem, not for directories, survives deletion of the other name). A symlink is a small file holding a path, can cross filesystems, and dangles if the target is removed. |
| What is an inode? | A filesystem structure holding a file's metadata (owner, mode, size, timestamps, block pointers), but **not its name**. Names live in directory entries pointing to inode numbers. Running out of inodes gives "No space left" with free bytes. |
| Why does `df` show a full disk but `du` does not add up? | Deleted files still held open by a process (`lsof +L1`), mount points hiding data underneath, reserved blocks, or sparse and special files. Restart or truncate the holder to reclaim space. |
| Explain Linux file permissions, setuid, setgid, sticky bit. | Read/write/execute for owner, group, other. `setuid` runs a binary as its owner, `setgid` as its group (on directories new files inherit the group), the sticky bit on a directory lets only owners delete their files (`/tmp`). |
| What does `chmod 755`, `644`, `600` mean? | `rwxr-xr-x` (executables, directories), `rw-r--r--` (ordinary files), `rw-------` (private keys, secrets). |
| What is the difference between `kill`, `kill -9`, `kill -15`? | `kill` sends SIGTERM (15), a catchable request to terminate gracefully. `kill -9` sends SIGKILL, which the kernel enforces with no cleanup. Escalate only if TERM fails. |
| What is the OOM killer? | When memory is exhausted, the kernel kills a process chosen by `oom_score` (memory use adjusted by `oom_score_adj`). Evidence: `dmesg`/`journalctl -k`, exit code 137. Prevent with limits (cgroups, `MemoryMax`), right-sizing and leak fixes. |
| How do you find what is listening on a port? | `ss -tulpn \| grep :PORT` or `lsof -i :PORT`. Check address (`127.0.0.1` vs `0.0.0.0`), the process, and firewall rules. |
| A service is unreachable. What do you check? | Process (`systemctl status`), socket (`ss`), local firewall (`nft`/`iptables`), DNS (`dig`), route (`ip r`, `mtr`), remote port (`nc -zv`: refused vs timeout), TLS (`openssl s_client`), application logs. |
| `Connection refused` vs `Connection timed out`? | Refused: the host answered with RST (nothing listening, or a REJECT rule). Timed out: no answer (packets dropped by a firewall, wrong route, host down). |
| What is `/proc`? | A virtual filesystem exposing kernel and process state (`/proc/PID/status`, `fd`, `limits`, `meminfo`). Works without extra tools. |
| How do you find what a hung process is doing? | `strace -p PID` (the blocking syscall), `lsof -p PID`, `/proc/PID/stack` and `wchan`, `pstack`/`gdb` for threads, `perf top`. State `D` indicates I/O wait. |
| What is a cgroup? | A kernel mechanism to limit and account CPU, memory, I/O and PIDs for groups of processes. Foundation of containers and of systemd's per-service limits. |
| Namespaces? | Kernel isolation of resources (PID, network, mount, UTS, IPC, user). Containers = namespaces + cgroups + a filesystem image. |
| How does DNS resolution work on Linux? | The C library follows `/etc/nsswitch.conf` (`hosts: files dns`): `/etc/hosts` first, then resolvers from `/etc/resolv.conf` (often a local stub like systemd-resolved). Use `getent hosts` to see what applications see, `dig` to query DNS directly. |
| TCP three-way handshake and states? | SYN, SYN-ACK, ACK. States: `LISTEN`, `SYN_SENT`, `ESTABLISHED`, `TIME_WAIT` (after active close, normal), `CLOSE_WAIT` (peer closed, local app has not: a bug). |
| What is swap, and when is it bad? | Disk space used to extend memory. Some swap is fine for cold pages. Constant swapping (`si`/`so` in `vmstat`) means memory pressure and severe slowdowns. |
| Page cache and `free` output? | Linux caches file data in spare RAM. `free` is low by design. Look at **available**. Drop caches only for tests (`echo 3 > /proc/sys/vm/drop_caches`), never as a "fix". |
| ext4 vs XFS? | Both journaling. XFS scales well for large files and parallel I/O, grows online but cannot shrink. ext4 is general purpose and can be shrunk offline. |
| What is LVM and why use it? | A layer of PV, VG and LV abstractions allowing resizing, snapshots and spanning disks. Grow online with `lvextend -r`. |
| How do you secure SSH? | Keys only, no root login, restrict users and groups, modern ciphers, `fail2ban`/rate limits, a bastion host, MFA, and patching. Validate with `sshd -t` and keep a second session open. |
| How do you patch a fleet safely? | Staged rollout (canary, then batches), health checks between batches, maintenance windows, automation (Ansible/Systems Manager), snapshots or immutable images for rollback, and reboots only when needed (`needs-restarting`, `/var/run/reboot-required`). |
| cron vs systemd timer? | Timers give journal logging, dependencies, `Persistent=`, randomised delay and resource controls. Cron is simpler and universal. Both need locking against overlap (`flock`) and an explicit environment. |
| What is SELinux and how do you troubleshoot it? | Mandatory access control on top of file permissions. Read denials (`ausearch -m avc`), fix labels (`semanage fcontext` + `restorecon`) or booleans. `setenforce 0` is a test, not a fix. |

### C1.2 Bash scripting

| Question | Answer to give |
|---|---|
| What does `set -euo pipefail` do, and its caveats? | `-e` exit on error, `-u` error on unset variables, `pipefail` fails a pipeline if any stage fails. Caveats: `-e` is ignored in conditions and `&&`/`||` lists, `local x=$(cmd)` masks failures, `((i++))` returns 1 when `i` is 0, and `grep` returning 1 aborts. Use it as a backstop, handle expected failures explicitly. |
| `$@` vs `$*`? | Quoted `"$@"` expands to each argument as a separate word (preserving spaces). `"$*"` joins them into one string. Unquoted, both re-split. Use `"$@"`. |
| `[ ]` vs `[[ ]]`? | `[` is the POSIX `test` command (needs careful quoting). `[[` is a Bash keyword: no word splitting or globbing, supports `=~`, `&&`, `||`, patterns, and `<` for strings. Use `[[` in Bash. |
| Why quote variables? | Unquoted expansions undergo **word splitting and globbing**, breaking on spaces and expanding `*`. It is the top source of bugs and injection. |
| Explain `2>&1` and why order matters. | Redirections apply left to right. `> f 2>&1` sends both to `f`. `2>&1 > f` points stderr at the *old* stdout and only stdout at `f`. |
| What is a subshell and what is its effect? | A child shell process (`( )`, `$( )`, pipeline stages, background jobs). Variable changes and `cd` inside do not affect the parent. |
| Why does `cmd \| while read` lose variables? | The loop body runs in a subshell. Use `< <(cmd)`, a here-string, or `shopt -s lastpipe`. |
| How do you read a file line by line correctly? | `while IFS= read -r line \|\| [[ -n $line ]]; do ...; done < file`. `IFS=` keeps whitespace, `-r` keeps backslashes, the `\|\|` clause handles a missing final newline. |
| How do you loop over files safely? | Globs (`for f in *.txt`, with `nullglob`), or `find -print0 \| while IFS= read -r -d '' f`. Never `for f in $(ls)`. |
| `$(...)` vs backticks? | `$(...)` nests cleanly and is easier to quote. Backticks are legacy. |
| What is parameter expansion? Give examples. | Built-in string operations: `${v:-d}` default, `${v:?msg}` required, `${v#p}`/`${v%p}` trim, `${v/a/b}` replace, `${#v}` length, `${v^^}` upper. No forks. |
| How do arrays and associative arrays work? | Indexed arrays `a=(x y)`, `"${a[@]}"`; associative `declare -A m; m[k]=v` (Bash 4+). Quote expansions, iterate `"${!m[@]}"` for keys. |
| How do you pass arguments to a function and return values? | Positional parameters `$1..`, `"$@"`. Return a **status** with `return N`, values via stdout (`$(f)`), globals, or namerefs (`local -n`). |
| What is `trap` and how do you use it? | Runs a command on signals or pseudo-signals (`EXIT`, `ERR`). Use `trap cleanup EXIT` to remove temp files on every exit path, and flag-setting handlers for graceful shutdown. |
| How do you prevent two instances of a script from running? | `flock -n` on a lock file via `exec {fd}>lock; flock -n $fd`. The lock vanishes when the process dies, unlike a PID file. |
| How do you make a script idempotent? | Describe desired state, check before acting, use `mkdir -p`, `ln -sfn`, atomic `mv`, `creates`-style guards, and `--dry-run`. |
| How do you debug a Bash script? | `bash -n` (syntax), `bash -x` / `set -x` with a custom `PS4`, `declare -p`, ShellCheck, and `trap ... ERR` with a stack trace. |
| How do you handle command-line options? | `getopts` for short options (`:` prefix for silent mode, `OPTARG`, `OPTIND`), a manual `while/case` loop for long options, and `--` to end options. |
| How do you run tasks in parallel? | Background jobs with `&` and `wait PID`, a pool with `wait -n`, `xargs -P N`, or GNU `parallel`. Bound the concurrency and collect exit codes. |
| What are common sources of Bash security bugs? | Unquoted variables, `eval` on data, predictable temp files, secrets in arguments, untrusted `PATH`, missing `--`, sourcing untrusted files, TOCTOU races. |
| How do you send logs and results? | Results on stdout, logs and errors on stderr, consistent timestamps and levels, and exit codes that match a documented contract. |
| What does `exec` do? | Replaces the shell process with a command (no fork), or with no command applies redirections to the current shell. Used in entrypoint scripts so the app receives signals. |
| How do you check that a command exists? | `command -v name >/dev/null 2>&1`. Not `which` (not portable, inconsistent exit codes). |
| `source` vs running a script? | `source` runs in the current shell (can set variables and functions in it). Executing starts a child process whose changes vanish when it exits. |
| `local x=$(cmd)` problem? | `local` succeeds, hiding `cmd`'s failure. Declare first (`local x`), then `x=$(cmd)`. |
| What is the difference between `;`, `&&`, `\|\|`, `&`, `\|`? | Sequence, run-if-success, run-if-failure, background, pipe. `A && B \|\| C` is not if/else. |
| How do you compare floating-point numbers? | Bash has none. Use `awk 'BEGIN{exit !(a < b)}'`, `bc -l`, or Python. |

---

## C2. Coding exercises with solutions

For each: **clarify the input and edge cases, state the approach, write idempotent and quoted code, test with a small case aloud, then mention production concerns (errors, large input, security).** All solutions below were run and asserted.

### Exercise 1: Word frequency (top N)

```bash
#!/usr/bin/env bash
# RUN
set -euo pipefail
text="the quick brown fox jumps over the lazy dog the end"
top=$(printf '%s\n' "$text" \
  | tr -s '[:space:]' '\n' | tr 'A-Z' 'a-z' \
  | sort | uniq -c | sort -k1,1nr -k2 \
  | awk 'NR <= 2 { print $2 "=" $1 }' | paste -sd' ')
[[ $top == "the=3 brown=1" ]]

# Pure Bash version with an associative array (no pipeline), good for small inputs
declare -A freq
for w in $text; do freq[$w]=$((${freq[$w]:-0} + 1)); done
[[ ${freq[the]} == 3 && ${freq[fox]} == 1 ]]
echo "word frequency ok"
```

| Aspect | Explanation |
|---|---|
| Pipeline idea | Split into words (`tr`), normalise case, `sort` so equal words are adjacent, `uniq -c` counts runs, `sort -k1,1nr -k2` orders by count descending then alphabetically (deterministic ties). |
| Complexity | O(n log n) from the sorts. Memory is bounded by `sort` (it spills to disk). |
| `awk 'NR <= 2'` instead of `head -2` | Avoids SIGPIPE on upstream stages under `pipefail` (see C3). |
| Associative array alternative | O(n) and no processes, but all distinct words in memory. Intentional `$text` word splitting is fine here because we want to split on whitespace. Say so. |

### Exercise 2: Safe bulk rename

```bash
#!/usr/bin/env bash
# RUN
set -euo pipefail
cd "$(mktemp -d)"
touch a.txt "b c.txt" -- -d.txt existing.md "existing.txt"
shopt -s nullglob
for f in ./*.txt; do
  new=${f%.txt}.md
  if [[ -e $new ]]; then
    echo "skip: $new exists" >&2
    continue
  fi
  mv -n -- "$f" "$new"                       # -n: never overwrite; --: file names that start with "-"
done
[[ -e a.md && -e "b c.md" && -e ./-d.md ]]
[[ -e existing.txt && -e existing.md ]]      # collision was skipped, nothing overwritten
echo "rename ok"
```

| Aspect | Explanation |
|---|---|
| `${f%.txt}.md` | Suffix replacement with a builtin, no `sed`/`basename` forks. |
| `./*.txt` and `--` | Safe for names with spaces and names starting with `-`. |
| Collision handling | Check for the target and use `mv -n`. Never silently overwrite. |
| Production | Print a plan first (dry run), log renames, and use `rename`/`mmv` only if you know their syntax differences (Perl `rename` vs util-linux `rename`). |

### Exercise 3: Column maths with awk (sum, max, average, second highest)

```bash
#!/usr/bin/env bash
# RUN
set -euo pipefail
cd "$(mktemp -d)"
printf '3\n9\n4\n9\n7\n' > nums
[[ $(awk '{ s += $1 } END { print s }' nums) == 32 ]]
[[ $(awk 'NR == 1 || $1 > m { m = $1 } END { print m }' nums) == 9 ]]
[[ $(awk '{ s += $1 } END { printf "%.1f", s / NR }' nums) == 6.4 ]]
[[ $(sort -rnu nums | sed -n 2p) == 7 ]]                 # second highest DISTINCT value
[[ $(sort -rn nums | uniq | sed -n 2p) == 7 ]]           # same, with uniq
echo "column maths ok"
```

| Aspect | Explanation |
|---|---|
| Single pass | `awk` accumulates as it reads: O(n) time, O(1) memory. |
| `NR == 1 \|\| $1 > m` | Initialises the max with the first line, which is correct even for all-negative numbers (initialising with `0` is wrong). |
| Second highest | `sort -rnu` sorts numerically, descending, unique, so line 2 is the second **distinct** value. Say whether duplicates count. |
| Edge cases | Empty input (`NR == 0`: division by zero in the average, so guard it), non-numeric lines (`$1 + 0`), and huge files. |

### Exercise 4: Largest files and usage per extension

```bash
#!/usr/bin/env bash
# RUN
set -euo pipefail
cd "$(mktemp -d)"
mkdir d
head -c 3000 /dev/zero > d/big.log
head -c 2000 /dev/zero > d/mid.log
head -c 100 /dev/zero > d/small.txt

[[ $(find d -type f -printf '%s %p\n' | sort -rn | awk 'NR <= 2 { print $2 }' | paste -sd' ') == "d/big.log d/mid.log" ]]

# Bytes per extension
by_ext=$(find d -type f -printf '%f %s\n' \
  | awk '{ n = split($1, p, "."); ext = (n > 1) ? p[n] : "(none)"; b[ext] += $2 }
         END { for (e in b) print e, b[e] }' | sort)
[[ $by_ext == $'log 5000\ntxt 100' ]]
echo "largest files ok"
```

| Aspect | Explanation |
|---|---|
| `find -printf` | GNU: `%s` size, `%p` path, `%f` name, `%T@` mtime epoch. Avoids parsing `ls`. |
| Names with spaces | `%s %p` keeps the path as the **rest of the line**. In `awk '{print $2}'` that would cut at a space, so for real use `-printf '%s\t%p\0'` with NUL handling, or use `$0` after removing the first field. State this limitation. |
| Group-by in awk | `b[ext] += $2` with `END` iteration, then `sort` for deterministic order. |

### Exercise 5: String functions in pure Bash (reverse, palindrome, IPv4)

```bash
#!/usr/bin/env bash
# RUN
set -euo pipefail

reverse() {
  local s=$1 out= i
  for ((i = ${#s} - 1; i >= 0; i--)); do out+=${s:i:1}; done
  printf '%s' "$out"
}
is_palindrome() {
  local s=${1,,}                      # lower case
  s=${s//[^a-z0-9]/}                  # keep letters and digits only
  [[ $s == "$(reverse "$s")" ]]
}
is_ipv4() {
  local ip=$1 re='^([0-9]{1,3})\.([0-9]{1,3})\.([0-9]{1,3})\.([0-9]{1,3})$' i
  [[ $ip =~ $re ]] || return 1
  for i in 1 2 3 4; do
    ((10#${BASH_REMATCH[i]} <= 255)) || return 1
  done
}

[[ $(reverse hello) == olleh ]]
is_palindrome "A man, a plan, a canal: Panama"
! is_palindrome "hello"
is_ipv4 192.168.1.1
is_ipv4 0.0.0.0
! is_ipv4 256.1.1.1
! is_ipv4 1.2.3
! is_ipv4 a.b.c.d
! is_ipv4 "1.2.3.4; rm -rf /"
echo "string functions ok"
```

| Aspect | Explanation |
|---|---|
| Reverse | Index from the end with `${s:i:1}`, append with `+=`. O(n) in Bash (each append may copy, so very long strings are slow). The one-liner `rev <<< "$s"` exists, but know the manual version. |
| Palindrome | Normalise first (case, non-alphanumerics), then compare with the reverse. |
| IPv4 | Regex for the shape, then **range-check each octet** (`10#` to avoid octal). The regex alone accepts `999.1.1.1`. |
| Anchors and security | `^...$` anchors make `"1.2.3.4; rm -rf /"` fail. Validation before use is the point. |
| Caveat | Leading zeros (`010`) are accepted here. Some systems treat them as octal. Decide a policy and document it. |

### Exercise 6: Parse command output (ps and ss samples)

```bash
#!/usr/bin/env bash
# RUN
set -euo pipefail
cd "$(mktemp -d)"
cat > ps.txt <<'EOF'
USER PID %CPU %MEM COMMAND
root 1 0.0 0.1 systemd
app 100 55.0 12.5 java
app 101 1.0 30.2 postgres
EOF
[[ $(awk 'NR > 1 && $4 > 10 { print $5 }' ps.txt | paste -sd,) == java,postgres ]]

cat > ss.txt <<'EOF'
State  Recv-Q Send-Q Local Address:Port Peer Address:Port Process
LISTEN 0      511    0.0.0.0:80         0.0.0.0:*     users:(("nginx",pid=812,fd=6))
LISTEN 0      128    127.0.0.1:5432     0.0.0.0:*     users:(("postgres",pid=900,fd=5))
LISTEN 0      128    [::]:22            [::]:*        users:(("sshd",pid=700,fd=3))
EOF
listeners=$(awk 'NR > 1 {
  n = split($4, a, ":"); port = a[n]                   # the port is after the LAST colon (IPv6 has many)
  match($NF, /\(\("[^"]+"/); name = substr($NF, RSTART + 3, RLENGTH - 4)
  print port, name }' ss.txt | paste -sd,)
[[ $listeners == "80 nginx,5432 postgres,22 sshd" ]]
echo "parsing ok"
```

| Aspect | Explanation |
|---|---|
| Header skip | `NR > 1`. Always inspect the header and field positions first. |
| Numeric compare | `$4 > 10` compares numerically because the field looks numeric. Force with `$4 + 0` if unsure. |
| IPv6 addresses | Split on `:` and take the **last** element. Naively using `-F:` breaks on `[::]:22`. |
| Reliability | Output formats can change between versions. Prefer machine-readable options (`ps -o`, `ss -H`, `--json` where available, `/proc`) over scraping, and pin the format in the script with explicit columns. |

### Exercise 7: Set operations and log windows

```bash
#!/usr/bin/env bash
# RUN
set -euo pipefail
cd "$(mktemp -d)"
printf 'web1\nweb2\ndb1\n' > prod
printf 'web2\ncache1\ndb1\n' > canary
[[ $(comm -12 <(sort prod) <(sort canary) | paste -sd,) == db1,web2 ]]       # in both
[[ $(comm -23 <(sort prod) <(sort canary) | paste -sd,) == web1 ]]          # only in prod
[[ $(sort -u prod canary | wc -l) == 4 ]]                                    # union
[[ $(awk 'NR == FNR { a[$1]; next } $1 in a' prod canary | sort | paste -sd,) == db1,web2 ]]   # intersection with awk

cat > app.log <<'EOF'
2025-10-10T13:00:01Z INFO a
2025-10-10T13:05:00Z ERROR b
2025-10-10T13:10:30Z ERROR c
2025-10-10T13:20:00Z INFO d
EOF
# ISO-8601 timestamps sort lexically, so string comparison selects a time window
n=$(awk -v from=2025-10-10T13:05:00Z -v to=2025-10-10T13:15:00Z '$1 >= from && $1 <= to && /ERROR/' app.log | wc -l)
[[ $n == 2 ]]
echo "set operations ok"
```

| Aspect | Explanation |
|---|---|
| `comm` | Requires **sorted** input. Columns: only-in-1, only-in-2, both. Suppress columns with `-1 -2 -3`. |
| `NR == FNR` | The two-file awk idiom: while `NR == FNR` we are reading the first file, so build a lookup; then filter the second file against it. O(n+m). |
| ISO-8601 | A fixed-width, most-significant-first format sorts correctly as text, so window selection needs no date parsing. Other formats (`10/Oct/2025`) do not. |

### Exercise 8: Rotate a log file by hand

```bash
#!/usr/bin/env bash
# RUN
set -euo pipefail
cd "$(mktemp -d)"

rotate() {                                   # keep at most $2 rotated copies: f.1 (newest) .. f.$2
  local f=$1 keep=$2 i
  for ((i = keep - 1; i >= 1; i--)); do
    if [[ -e $f.$i ]]; then mv -- "$f.$i" "$f.$((i + 1))"; fi      # shift: .2 -> .3, .1 -> .2
  done
  if [[ -e $f ]]; then mv -- "$f" "$f.1"; fi
  : > "$f"                                   # new empty log (a real daemon needs a HUP or copytruncate)
}

for v in v1 v2 v3 v4; do echo "$v" > app.log; rotate app.log 3; done
[[ $(< app.log.1) == v4 && $(< app.log.2) == v3 && $(< app.log.3) == v2 ]]
[[ ! -e app.log.4 && ! -s app.log ]]
echo "rotate ok"
```

| Aspect | Explanation |
|---|---|
| Shift from the oldest end | Moving `.2` to `.3` **before** `.1` to `.2` avoids overwriting. The oldest copy falls off when `.keep` is overwritten. |
| Real life | Use `logrotate`. The point of the exercise: ordering, `mv --`, and that a running process holds the old inode until it reopens the file (signal it, or use `copytruncate`). |

### Exercise 9: Retry with exponential backoff and jitter

```bash
#!/usr/bin/env bash
# RUN
set -euo pipefail

# retry MAX BASE CAP SLEEPER cmd args...   (SLEEPER is injected so tests are instant)
retry_backoff() {
  local max=$1 base=$2 cap=$3 sleeper=$4 attempt ceiling delay
  shift 4
  for ((attempt = 1; attempt <= max; attempt++)); do
    if "$@"; then return 0; fi
    ((attempt == max)) && break
    ceiling=$((base * 2 ** (attempt - 1)))
    ((ceiling > cap)) && ceiling=$cap
    delay=$((RANDOM % (ceiling + 1)))                # "full jitter": uniform in [0, ceiling]
    "$sleeper" "$delay"
  done
  return 1
}

delays=()
record() { delays+=("$1"); }
calls=0
flaky() { calls=$((calls + 1)); ((calls >= 4)); }    # fails three times, then succeeds

retry_backoff 5 1 4 record flaky
[[ $calls == 4 && ${#delays[@]} == 3 ]]
((delays[0] <= 1 && delays[1] <= 2 && delays[2] <= 4))    # ceilings: 1, 2, 4 (capped)

calls=-100; delays=()
! retry_backoff 3 1 4 record flaky                   # never succeeds: returns failure after 3 attempts
[[ ${#delays[@]} == 2 ]]                             # no sleep after the final attempt
echo "retry ok"
```

| Aspect | Explanation |
|---|---|
| Exponential backoff | The wait ceiling doubles each attempt (1, 2, 4 ...) up to a cap, giving a struggling service room to recover. |
| Jitter | A random delay in `[0, ceiling]` prevents the **thundering herd**, where many clients retry in lock-step. |
| `RANDOM` | A Bash variable returning 0 to 32767. Good enough for jitter, **not** for security. |
| Retry only what is safe | Idempotent operations and transient errors (timeouts, 429, 5xx). Never blindly retry non-idempotent writes. |
| Injected `sleeper` | Makes the function testable without real waiting. |
| No sleep after the last attempt | Saves time and is the usual off-by-one bug. |

### Exercise 10: Concurrent host checks with a summary and a correct exit code

```bash
#!/usr/bin/env bash
# RUN
set -euo pipefail
cd "$(mktemp -d)"

# check_host is injectable: production would run `ssh -o BatchMode=yes host true`
check_host() { [[ $1 != down* ]]; }

hosts=(web1 down1 web2 down2 web3)
max_jobs=2
for h in "${hosts[@]}"; do
  while (($(jobs -rp | wc -l) >= max_jobs)); do wait -n || true; done
  ( if check_host "$h"; then echo "$h up" > "res.$h"; else echo "$h DOWN" > "res.$h"; fi ) &
done
wait

report=$(cat res.* | sort)
[[ $(grep -c DOWN <<< "$report") == 2 ]]
down=$(grep -c DOWN <<< "$report" || true)
[[ $down == 2 ]]
status=0; ((down == 0)) || status=1                 # exit status reflects the result, for the scheduler
[[ $status == 1 ]]
echo "$report"
echo "fan-out ok"
```

| Aspect | Explanation |
|---|---|
| One result file per job | Avoids interleaved output and races. Collect and sort after `wait` for deterministic reports. |
| Bounded pool | `wait -n` refills slots. Never start 1,000 SSH sessions at once. |
| `grep -c ... \|\| true` | `grep -c` exits 1 when the count is 0, which would abort under `set -e`. |
| Exit status | Non-zero if any host is down, so cron, systemd or CI can alert. |
| Production alternatives | Ansible (`ansible all -m ping`), `pdsh`, `parallel-ssh`. Say you would use them at scale. |

### Exercise 11: Idempotent configuration change (the Ansible mindset in Bash)

```bash
#!/usr/bin/env bash
# RUN
set -euo pipefail
cd "$(mktemp -d)"
printf '# sshd\n#PermitRootLogin yes\nPort 22\n' > sshd_config

# Ensure "Key value" is present exactly once; return 0 if changed, 1 if already correct
ensure_line() {
  local file=$1 key=$2 value=$3 tmp
  if grep -qx "$key $value" "$file"; then return 1; fi         # already correct: do nothing
  tmp=$(mktemp "$file.XXXXXX")
  awk -v k="$key" -v v="$value" '
    $1 == k || $0 ~ "^#" k "[ \t]" { if (!done) { print k, v; done = 1 }; next }
    { print }
    END { if (!done) print k, v }' "$file" > "$tmp"
  chmod --reference="$file" "$tmp"
  mv -- "$tmp" "$file"
}

ensure_line sshd_config PermitRootLogin no && changed1=yes || changed1=no
ensure_line sshd_config PermitRootLogin no && changed2=yes || changed2=no
[[ $changed1 == yes && $changed2 == no ]]                       # second run: no change (idempotent)
[[ $(grep -c '^PermitRootLogin no$' sshd_config) == 1 ]]
grep -qx 'Port 22' sshd_config
[[ $(grep -c PermitRootLogin sshd_config) == 1 ]]               # the commented line was replaced, not duplicated
echo "idempotent edit ok"
```

| Aspect | Explanation |
|---|---|
| Idempotency | Running twice leaves the same state and reports "no change" the second time. The return status says whether something changed, which is how you decide to reload a service. |
| Replace, do not append | The commented default is replaced in place, so there is exactly one effective line. |
| Atomic and safe | Write a temp file, keep the mode, `mv` over the original. For `sshd_config` also validate before applying: `sshd -t -f "$tmp"`. |
| Real answer | Use config management (Ansible `lineinfile`/`template`). The exercise tests whether you understand **desired state**. |

---

## C3. Gotchas and one-liner challenges

### C3.1 Gotchas, each demonstrated

```bash
#!/usr/bin/env bash
# RUN
set -uo pipefail                                   # NO -e here: we deliberately provoke failures
cd "$(mktemp -d)"
t() { bash -c "$1" 2>&1; }

# 1. for f in $(ls): splits on spaces, so "a b" becomes two items
touch "a b"; n=0; for f in $(ls); do n=$((n + 1)); done
[[ $n == 2 ]]                                               # two words, though only ONE file exists

# 2. head with pipefail: SIGPIPE makes the pipeline fail (status 141 = 128 + 13)
[[ $(t 'set -o pipefail; yes | head -1 > /dev/null; echo $?') == 141 ]]

# 3. cd failure: the script keeps going in the WRONG directory
[[ $(t 'cd /nonexistent 2>/dev/null; pwd') == "$(pwd)" || true ]]
[[ $(t 'cd /nonexistent 2>/dev/null || { echo aborted; exit 1; }; echo continued') == aborted ]]   # safe form

# 4. The empty-variable disaster (echo only!): rm -rf "$DIR"/* with DIR unset or empty
[[ $(t 'DIR=; echo rm -rf "$DIR"/*') == 'rm -rf /bin /boot /dev'* ]]        # the glob became /*
[[ $(t 'DIR=; echo rm -rf "${DIR:?DIR is empty}"/*') == *'DIR is empty'* ]] # :? stops it

# 5. $(...) strips ALL trailing newlines
v=$(printf 'a\n\n\n'); [[ $v == a ]]

# 6. read without -r eats backslashes; without IFS= trims whitespace
read x <<< 'a\tb'; [[ $x == 'atb' ]]
read -r x <<< 'a\tb'; [[ $x == 'a\tb' ]]
IFS= read -r x <<< '  pad  '; [[ $x == '  pad  ' ]]
read -r x <<< '  pad  '; [[ $x == 'pad' ]]

# 7. Assignment with spaces runs a COMMAND
[[ $(t 'x = 5') == *'command not found'* ]]

# 8. Unquoted variable in [ ]
e=""
[[ $(t '[ $e = x ]; echo $?') == *'unary operator expected'*2 ]] || [[ $(t 'e=""; [ $e = x ]; echo $?') == *2 ]]

# 9. String vs numeric comparison
[[ 10 < 9 ]]; [[ $? -eq 0 ]]                                # TRUE as strings
((10 < 9)); [[ $? -ne 0 ]]                                  # false numerically

# 10. Default vs "unset or empty"
unset z; e=""
[[ ${e-d} == '' && ${e:-d} == d && ${z-d} == d ]]

# 11. Case of A && B || C
r=$(true && false || echo C); [[ $r == C ]]

# 12. Integer with leading zero is octal
[[ $(t 'echo $((08 + 1))') == *'value too great for base'* ]]
[[ $((10#08 + 1)) == 9 ]]

# 13. Word splitting on a command substitution used for an array
files=($(printf 'a b\nc\n')); [[ ${#files[@]} == 3 ]]       # WRONG: 3 words
mapfile -t files < <(printf 'a b\nc\n'); [[ ${#files[@]} == 2 ]]   # right: 2 lines

# 14. Variables set in a subshell vanish
(inner=1); [[ -z ${inner:-} ]]

# 15. echo and special values
[[ $(printf '%s' '-n') == '-n' ]]                           # printf is safe for any value; echo -n would print nothing
echo "gotchas ok"
```

| # | Gotcha | Fix |
|---|---|---|
| 1 | `for f in $(ls)` splits names | glob (`*`), or `find -print0` + `read -d ''` |
| 2 | `cmd \| head` under `pipefail` returns 141 | Let the pipeline finish (`awk 'NR<=N'`), or tolerate status 141 explicitly |
| 3 | `cd dir` fails and the script continues | `cd dir \|\| exit 1`, or `set -e` plus `( cd dir && ... )` |
| 4 | `rm -rf "$DIR"/*` with an empty `DIR` becomes `rm -rf /*` | `"${DIR:?}"`, `set -u`, validate before use |
| 5 | `$(...)` strips trailing newlines | Append a sentinel (`v=$(cmd; echo x); v=${v%x}`) if they matter |
| 6 | `read` without `-r`/`IFS=` mangles input | `IFS= read -r` |
| 7 | `x = 5` runs a command named `x` | no spaces around `=` |
| 8 | `[ $e = x ]` with an empty `e` is a syntax error | quote, or use `[[ ]]` |
| 9 | `<` inside `[[ ]]` is a **string** comparison | `-lt` or `(( ))` for numbers |
| 10 | `${v-d}` vs `${v:-d}` | colon = unset **or empty** |
| 11 | `A && B \|\| C` is not if/else | use `if` |
| 12 | `08` and `09` are invalid octal | `10#08` |
| 13 | `arr=($(cmd))` splits on spaces and globs | `mapfile -t arr < <(cmd)` |
| 14 | Subshell changes are lost | `< <(...)`, `lastpipe`, or redesign |
| 15 | `echo` mishandles `-n`, `-e`, backslashes | `printf '%s\n' "$x"` |

### C3.2 One-liner challenges (cover the right side and try)

| Task | One-liner |
|---|---|
| Count unique client IPs in an access log | `awk '{print $1}' access.log \| sort -u \| wc -l` |
| Show the 5 biggest directories under `/var` | `du -xh --max-depth=1 /var 2>/dev/null \| sort -rh \| head -6` |
| List files changed in the last hour | `find . -type f -mmin -60` |
| Delete files older than 30 days (preview first) | `find /data -type f -mtime +30 -print` then `-delete` |
| Replace `foo` with `bar` in all `.conf` files | `grep -rl foo --include='*.conf' . \| xargs -r sed -i.bak 's/foo/bar/g'` |
| Print the 3rd column of `ls -l` | `ls -l \| awk '{print $3}'` |
| Lines in file A but not in file B | `comm -23 <(sort A) <(sort B)` |
| Show processes sorted by memory | `ps aux --sort=-%mem \| head` |
| Kill all processes named `worker` | `pkill -x worker` (preview: `pgrep -a -x worker`) |
| Find the process using port 8080 | `ss -tulpn \| grep :8080` or `lsof -i :8080` |
| Check if a port is open with only Bash | `timeout 2 bash -c '</dev/tcp/HOST/PORT' && echo open` |
| Convert epoch to date | `date -d @1760104536 -u` |
| Print lines 10 to 20 | `sed -n '10,20p' file` |
| Remove blank lines and comments | `grep -Ev '^\s*(#\|$)' file` |
| Total size of files matching a pattern | `find . -name '*.log' -printf '%s\n' \| awk '{s+=$1} END {print s}'` |
| Repeat a command every 2 seconds | `watch -n2 'ss -s'` |
| Tail a log and highlight errors | `tail -F app.log \| grep --color=always -E 'ERROR\|$'` |
| Sum a column of numbers | `awk '{s+=$1} END {print s}' file` |
| Reverse the lines of a file | `tac file` |
| Show which package owns a file | `dpkg -S /usr/bin/ssh` or `rpm -qf /usr/bin/ssh` |
| Which of my hosts answer SSH | `xargs -a hosts -P10 -I{} sh -c 'nc -z -w2 {} 22 && echo {}'` |

---

## C4. Scenario questions

For each scenario, answer in this order: **what you check first, what the output means, the likely cause, the fix, and how you prevent it.**

| Scenario | Approach |
|---|---|
| **A cron job works by hand but not from cron** | Cron has a minimal environment: tiny `PATH`, no login profile, `sh` as shell, different `umask` and working directory. Use absolute paths, set `PATH`, `cd` explicitly, redirect output to a log (`>> log 2>&1`), escape `%`. Reproduce with `env -i HOME=$HOME SHELL=/bin/sh PATH=/usr/bin:/bin bash script`. |
| **Disk shows 100 percent but I cannot find large files** | `df -i` (inodes), `lsof +L1` (deleted but open files), a mount hiding data (`mount --bind / /mnt/root` to look underneath), reserved blocks (`tune2fs -l`). |
| **Load average is 30 on an 8-core host but CPU is idle** | Tasks stuck in `D` state: `ps aux \| awk '$8 ~ /D/'`, `iostat -xz 1`, `dmesg` for I/O errors, NFS hangs (`mount`, `nfsstat`), a failing disk. High load is not always CPU. |
| **A process was killed and nothing is in its logs** | `dmesg -T \| grep -i 'killed process'` / `journalctl -k` for the OOM killer, `systemctl status` for `status=137/KILL`, cgroup limits (`MemoryMax`, Kubernetes limits). Fix memory use or limits. |
| **SSH login takes 30 seconds** | Usually server-side DNS: reverse lookup of the client (`UseDNS`), or GSSAPI auth attempts. `ssh -vvv` shows where it stalls. Set `UseDNS no` and `GSSAPIAuthentication no` after checking resolver health. |
| **Permission denied although the file is mode 777** | A parent directory lacks `x` (`namei -l path`), the filesystem is mounted `noexec`/`ro`, SELinux/AppArmor denial (`ausearch`, `aa-status`), an ACL, the immutable flag (`lsattr`), or the file is a script with a bad shebang or CRLF. |
| **`No space left on device` when writing, but `df` has space** | Inodes exhausted (`df -i`), a quota, a full `/tmp` or separate mount, or a full log partition for a specific path. |
| **Service fails to start after a config change** | `systemctl status -l`, `journalctl -u`, validate the config with the tool's own check (`nginx -t`, `sshd -t`, `visudo -c`), diff against the last known good (config in Git), roll back, then reload. |
| **Too many open files** | Compare `ls /proc/PID/fd \| wc -l` with `/proc/PID/limits`. Raise `LimitNOFILE` in the unit (not `ulimit`), and look for a descriptor leak (`lsof -p`). |
| **DNS fails intermittently** | `dig @each-resolver`, `resolvectl status`, check `/etc/resolv.conf`, search domains and `ndots`, UDP vs TCP truncation, conntrack drops, resolver rate limits. Use `tcpdump port 53` to see queries and answers. |
| **Clock drift broke TLS and logs** | `timedatectl`, `chronyc tracking`, check NTP reachability and the time source. Step the clock once (`chronyc makestep`), then monitor offset. |
| **A server is unresponsive; you cannot SSH** | Check from outside (`ping`, `nc -zv host 22`), the cloud console and serial console, load/OOM thrash (swap storms make SSH time out), disk full, network ACLs. Reboot only after capturing evidence if possible. |
| **A deploy script sometimes leaves the app half-updated** | Make it atomic: unpack to a new release directory, switch a symlink (`ln -sfn`), reload, verify health, keep the previous release for rollback, and use `flock` against concurrent deploys. |
| **Two cron instances overlap** | Wrap in `flock -n /run/job.lock`, or use a systemd timer (a service does not overlap with itself). Add a timeout (`timeout 55m`). |
| **Logs fill the disk** | Identify (`du`, `lsof +L1`), free space safely (`truncate -s 0`, vacuum journald), fix rotation (`logrotate` with `postrotate`), add retention limits and an alert at 80 percent. |
| **Write a script to restart a service if unhealthy** | Prefer systemd (`Restart=on-failure`, `WatchdogSec`). If scripting: check N consecutive failures, back off, limit restarts per hour, log and alert, avoid flapping (B9.1). |
| **A pipeline in your script silently loses an error** | Missing `pipefail`, or an error masked by `local x=$(...)`, `|| true`, or a subshell. Add `set -o pipefail`, check `PIPESTATUS`, and test failure paths. |
| **Rollout of a config change to 500 hosts** | Test on one host (`--limit`), validate with the tool's check, canary batch, health checks between batches, stop on failure percentage, keep the previous config, automate with Ansible rather than ad hoc SSH loops. |

---

## C5. Cheatsheet and study plan

### C5.1 Commands by question

| Question | Commands |
|---|---|
| What is running? | `ps aux`, `ps -eo ...`, `pgrep -af`, `top`, `systemctl list-units --failed` |
| Why is it slow? | `uptime`, `vmstat 1`, `iostat -xz 1`, `mpstat -P ALL 1`, `pidstat 1`, `free -h`, `dmesg -T` |
| Why did it die? | `journalctl -u X`, `systemctl status X`, `dmesg -T`, exit code (137, 143, 127) |
| What is it doing? | `strace -f -T -p`, `lsof -p`, `/proc/PID/*`, `perf top` |
| Disk problems? | `df -hT`, `df -i`, `du -xh`, `lsof +L1`, `iostat -x`, `smartctl -a` |
| Network problems? | `ip a`, `ip r`, `ss -tulpn`, `dig`, `curl -w`, `nc -zv`, `mtr`, `tcpdump`, `nft list ruleset` |
| Who/what changed? | `last`, `journalctl --since`, `find -mtime`, `rpm -Va`/`debsums`, Git history of config, `auditctl`/`ausearch` |
| Users and access | `id`, `getent`, `sudo -l`, `chage -l`, `namei -l`, `getfacl`, `lastb` |
| Text and logs | `grep -E`, `awk`, `sed`, `sort \| uniq -c`, `cut`, `tail -F`, `journalctl` |

### C5.2 Bash idioms at a glance

| Task | Idiom |
|---|---|
| Strict mode | `set -Eeuo pipefail` (know the traps) |
| Script directory | `dir=$(cd -- "$(dirname -- "${BASH_SOURCE[0]}")" && pwd)` |
| Required variable | `: "${VAR:?VAR must be set}"` |
| Default value | `${VAR:-default}` |
| Check dependency | `command -v tool >/dev/null 2>&1 \|\| die "missing tool"` |
| Temp dir with cleanup | `tmp=$(mktemp -d); trap 'rm -rf "$tmp"' EXIT` |
| Lock | `exec {fd}>/run/x.lock; flock -n "$fd" \|\| exit 3` |
| Read lines | `while IFS= read -r line \|\| [[ -n $line ]]; do ...; done < file` |
| Lines into an array | `mapfile -t arr < <(cmd)` |
| Safe file loop | `find ... -print0 \| while IFS= read -r -d '' f; do ...; done` |
| Forward arguments | `exec cmd "$@"` |
| Build a command | `args=(-a -b); [[ $x ]] && args+=(--x "$x"); cmd "${args[@]}"` |
| Retry | loop with backoff and jitter, bounded attempts |
| Timeout | `timeout 30 cmd` (status 124) |
| Parallel with a cap | `xargs -P N` or `jobs -rp` and `wait -n` |
| Atomic file write | write to `mktemp` in the same directory, then `mv` |
| Logging | `log() { printf '%s %s\n' "$(date -u +%FT%TZ)" "$*" >&2; }` |
| Exit codes | `0` ok, `1` failure/alert, `2` usage, `3+` runtime errors, documented |

### C5.3 Production-readiness checklist for a script

- [ ] Shebang, header comment, usage text, `--help`, and a documented exit-code contract
- [ ] Strict mode understood and combined with explicit error handling
- [ ] **Every expansion quoted**, arrays for argument lists, `--` before user-supplied names
- [ ] Input validated at the boundary (allow-list regex, ranges), no `eval` on data
- [ ] Results on stdout, logs on stderr, timestamps and levels
- [ ] `trap ... EXIT` cleanup, `mktemp` for temp files, `umask` where needed
- [ ] Locking against overlapping runs (`flock`), timeouts on every external call
- [ ] Idempotent, with `--dry-run` for destructive operations, hard limits, and audit output
- [ ] Dependencies checked up front (`command -v`), absolute paths or a fixed `PATH` under cron
- [ ] Testable: functions, `main` behind a source guard, injectable commands
- [ ] `shellcheck` clean, `shfmt` formatted, tested (Bats or a harness), run in CI
- [ ] Versioned, deployed by package or config management, scheduled by systemd or cron with monitoring on exit codes

### C5.4 Study plan (14 days)

| Days | Focus | Practice |
|---|---|---|
| 1 | A1 to A3: mental model, files, text tools | Type the access-log analysis from memory. Master `find`, `grep -E`, `sort \| uniq -c`, `awk` group-by. |
| 2 | A4 to A5: users, permissions, processes, systemd | Create a user, set ACLs, write a systemd unit, read `journalctl`. Explain signals and exit codes 126, 127, 137, 143. |
| 3 | A6: performance (USE method) | Run the first 60 seconds on a real host. Explain `vmstat`, `iostat`, load average and `free`. |
| 4 | A7: networking | Debug a refused vs timed-out connection with `ss`, `dig`, `curl -w`, `nc`, `tcpdump`. |
| 5 | A8 to A9: storage, packages, scheduling, runbooks | Grow an LVM volume in a lab, write a cron and a timer, rehearse the four runbooks aloud. |
| 6 | B1 to B3: planning, expansion, quoting, strict mode | Re-run the strict-mode and quoting demos. Explain the six expansion steps. |
| 7 | B4 to B6: variables, arrays, control flow, I/O | Do exercises 2, 3, 5 with no notes. Explain `2>&1` ordering and the subshell pipeline bug. |
| 8 | B7 to B8: text processing, the production template | Rebuild `diskwatch.sh` from scratch with options, logging, trap, lock. |
| 9 | B9: real SRE scripts | Write the backup-with-rotation and the safe prune scripts. |
| 10 | B10: traps, debugging, performance, portability | Write a graceful-shutdown worker. Time builtin vs external loops. |
| 11 | B11: ShellCheck, security, tests, CI | Lint your scripts, fix every finding, write a Bats test. |
| 12 | C2 exercises 1 to 6 | Solve each in 15 minutes, aloud, with edge cases. |
| 13 | C2 exercises 7 to 11, C3 gotchas | Same, then recite the gotchas table. |
| 14 | Mock interview | One live-coding script, one troubleshooting scenario (C4), and concept questions from C1. |

---

### Final mental checklist before you write any shell

1. **What is the contract** (inputs, outputs, exit codes), and is Bash the right tool?
2. **What can fail**, and what happens next: retry, skip, abort, clean up?
3. **Is every variable quoted**, every list an array, every option list ended with `--`?
4. **Is it safe to run twice, or at the same time**, and is there a dry run for anything destructive?
5. **How do I know it worked**: exit code, log lines, metric?
6. **What is the blast radius** if my input or my assumptions are wrong?
7. **How do I test it** without touching production (fakes, injected commands, `shellcheck`)?




