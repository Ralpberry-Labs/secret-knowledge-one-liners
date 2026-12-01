# Secret Knowledge One-Liners: Useful Linux and macOS Shell Commands for Sysadmins and Developers

**Secret Knowledge One-Liners** is a curated collection of **useful shell one-liners for sysadmins, DevOps engineers and developers**: find and clean files, process text with `grep`, `sed`, `awk` and `jq`, check disk usage, hunt down processes and open ports, debug networks and TLS, work faster with SSH, Git and Docker. Each command is short, commented and ready to paste into Bash or Zsh on Linux, with notes where macOS (BSD tools) differs.

Last reviewed: December 2026.

## Table of contents

- [Before you paste](#before-you-paste)
- [Files and directories](#files-and-directories)
- [Finding files](#finding-files)
- [Disk usage](#disk-usage)
- [Text processing](#text-processing)
- [sed](#sed)
- [awk](#awk)
- [JSON and YAML with jq and yq](#json-and-yaml-with-jq-and-yq)
- [Processes](#processes)
- [Memory and CPU](#memory-and-cpu)
- [Networking](#networking)
- [HTTP with curl](#http-with-curl)
- [DNS](#dns)
- [TLS and certificates](#tls-and-certificates)
- [SSH and remote copy](#ssh-and-remote-copy)
- [Users and permissions](#users-and-permissions)
- [systemd and logs](#systemd-and-logs)
- [Archives and compression](#archives-and-compression)
- [Git](#git)
- [Docker](#docker)
- [Kubernetes](#kubernetes)
- [Dates and time](#dates-and-time)
- [Shell productivity](#shell-productivity)
- [Random and handy](#random-and-handy)
- [Safety checklist for destructive commands](#safety-checklist-for-destructive-commands)
- [FAQ](#faq)
- [Where to go next](#where-to-go-next)
- [Contributing](#contributing)
- [More free resources](#more-free-resources)

## Before you paste

- **Read before you run.** Anything with `rm`, `-delete`, `xargs`, `dd`, `chmod -R`, `chown -R`, `sed -i` or `docker ... prune` changes things. Run the read-only version first (drop `-delete`, add `echo` in front of the action).
- **GNU vs BSD.** Linux ships GNU coreutils; macOS ships BSD versions. The main differences used here: `sed -i ''` on macOS vs `sed -i` on Linux, `date -d` (GNU) vs `date -v`/`-j` (BSD), `stat -c` (GNU) vs `stat -f` (BSD), and `find -printf` (GNU only). On macOS, `brew install coreutils findutils gnu-sed` gives you GNU versions as `gdate`, `gfind`, `gsed` and so on.
- **Quote variables and filenames.** Spaces and newlines in names break unquoted commands. Prefer `find -print0 | xargs -0` or `find -exec ... {} +`.
- **Placeholders** look like `<host>`, `<pid>`, `<file>`. Replace them, including the angle brackets.
- Commands needing root are prefixed with `sudo`.

## Files and directories

```bash
# Create nested directories in one go
mkdir -p project/{src,tests,docs}

# Make a dated backup copy of a file
cp -p nginx.conf "nginx.conf.$(date +%F)"

# Quick backup with brace expansion: creates config.yml.bak
cp config.yml{,.bak}

# Compare two directories (files only in one, or different)
diff -rq dir1/ dir2/

# Sync a directory, preserving permissions and times, deleting extras (dry run first with -n)
rsync -avh --delete -n src/ dest/
rsync -avh --delete src/ dest/

# Count files in a directory tree
find . -type f | wc -l

# Count lines of code by file extension
find . -name '*.py' -not -path './.venv/*' -print0 | xargs -0 cat | wc -l

# Rename all .jpeg files to .jpg in the current folder
for f in *.jpeg; do mv -- "$f" "${f%.jpeg}.jpg"; done

# Lowercase every filename in the current folder (skips names that are already lowercase)
for f in *; do lc=$(printf '%s' "$f" | tr '[:upper:]' '[:lower:]'); [ "$f" != "$lc" ] && mv -i -- "$f" "$lc"; done

# Replace spaces in filenames with underscores
for f in *\ *; do mv -- "$f" "${f// /_}"; done

# Empty a log file without deleting it (keeps the file handle valid for the writer)
: > /var/log/app.log

# Create a file of a given size (fast, sparse on most filesystems)
truncate -s 1G test.img          # Linux; on macOS: mkfile -n 1g test.img

# Show the full path of a file
realpath file.txt

# Show a tree of directories only, two levels deep (needs the tree package)
tree -d -L 2

# Watch a directory for changes every 2 seconds
watch -n 2 'ls -lt | head'       # macOS: brew install watch
```

## Finding files

```bash
# Files modified in the last 24 hours
find . -type f -mtime -1

# Files modified in the last 30 minutes
find . -type f -mmin -30

# Files larger than 100 MB, biggest first
find / -xdev -type f -size +100M -exec ls -lh {} + 2>/dev/null | sort -k5 -rh | head -20

# Empty files and empty directories
find . -type f -empty
find . -type d -empty

# Delete empty directories (preview first without -delete)
find . -type d -empty -delete

# Delete files older than 14 days in a log folder (preview first by removing -delete)
find /var/log/myapp -type f -name '*.log' -mtime +14 -delete

# Find by name, case-insensitive
find . -iname '*readme*'

# Find files owned by a user
find /srv -user deploy

# Find world-writable files (security audit)
find / -xdev -type f -perm -0002 2>/dev/null

# Find setuid binaries (security audit)
find / -xdev -perm -4000 -type f 2>/dev/null

# Find broken symlinks
find . -xtype l                   # GNU find; on macOS use: find -L . -type l

# Search file contents recursively, showing line numbers
grep -rn "TODO" --include='*.js' .

# List only filenames that contain a string
grep -rl "password" /etc 2>/dev/null

# Faster search with ripgrep (respects .gitignore)
rg -n "connection refused" --glob '*.log'

# Find duplicate files by checksum (GNU uniq)
find . -type f -exec md5sum {} + | sort | uniq -w32 -dD

# Most recently modified files in a tree
find . -type f -printf '%T@ %p\n' | sort -n | tail -10 | cut -d' ' -f2-   # GNU find
```

## Disk usage

```bash
# Free space per filesystem, human readable
df -h

# Free inodes (a full inode table looks like "disk full" with space left)
df -i

# Size of each item in the current folder, sorted
du -sh -- * .[!.]* 2>/dev/null | sort -h

# Top 10 biggest directories under /var
sudo du -xh /var --max-depth=2 2>/dev/null | sort -rh | head -10   # macOS: du -xh -d 2

# Interactive disk usage browser (install ncdu)
ncdu -x /

# Find deleted files that are still held open (space not freed until the process closes them)
sudo lsof +L1

# Block devices and mount points
lsblk -f

# Disk I/O per device every 2 seconds (sysstat package)
iostat -xz 2

# Which processes are doing disk I/O right now
sudo iotop -o
```

## Text processing

```bash
# Count unique lines, most frequent first
sort file.txt | uniq -c | sort -rn | head

# Remove duplicate lines but keep the original order
awk '!seen[$0]++' file.txt

# Show lines 100 to 120 of a file
sed -n '100,120p' file.txt

# Follow a log and show only errors (line-buffered so output appears immediately)
tail -F app.log | grep --line-buffered -i error

# Lines in file A that are not in file B (both sorted)
comm -23 <(sort a.txt) <(sort b.txt)

# Lines common to both files
comm -12 <(sort a.txt) <(sort b.txt)

# Side-by-side diff
diff -y --suppress-common-lines old.txt new.txt

# Extract all email addresses
grep -Eo '[[:alnum:]._%+-]+@[[:alnum:].-]+\.[[:alpha:]]{2,}' file.txt | sort -u

# Extract all IPv4 addresses
grep -Eo '([0-9]{1,3}\.){3}[0-9]{1,3}' access.log | sort -u

# Top 10 client IPs in an nginx or Apache access log
awk '{print $1}' access.log | sort | uniq -c | sort -rn | head

# Top requested paths
awk '{print $7}' access.log | sort | uniq -c | sort -rn | head

# Count HTTP status codes
awk '{print $9}' access.log | sort | uniq -c | sort -rn

# Convert Windows line endings to Unix
sed -i 's/\r$//' file.txt              # macOS: sed -i '' $'s/\r$//' file.txt

# Remove blank lines
sed '/^[[:space:]]*$/d' file.txt

# Join lines with commas
paste -sd, file.txt

# Print a column from a CSV (simple CSV without quoted commas)
cut -d, -f3 data.csv

# Show a CSV as an aligned table
column -s, -t < data.csv | less -S

# Lowercase / uppercase
tr '[:upper:]' '[:lower:]' < in.txt

# Word frequency
tr -cs '[:alpha:]' '\n' < book.txt | tr '[:upper:]' '[:lower:]' | sort | uniq -c | sort -rn | head -20

# Number the lines of a file
nl -ba file.txt

# Wrap long lines at 80 characters on word boundaries
fold -s -w 80 file.txt

# Grep with context: 3 lines before and after each match
grep -C 3 'Traceback' app.log

# Grep for several patterns
grep -E 'error|warn|fatal' app.log

# Invert match: hide comments and blank lines in a config
grep -Ev '^[[:space:]]*(#|$)' /etc/ssh/sshd_config
```

## sed

```bash
# Replace the first match on each line
sed 's/foo/bar/' file.txt

# Replace all matches, edit in place (GNU), keeping a .bak backup (works on both GNU and macOS)
sed -i.bak 's/foo/bar/g' file.txt

# Use a different delimiter when the pattern has slashes
sed 's|/usr/local|/opt|g' paths.txt

# Replace only on lines matching a pattern
sed '/^server_name/s/example\.com/example.org/' nginx.conf

# Delete lines matching a pattern
sed '/DEBUG/d' app.log

# Insert a line before / append after a match (GNU sed one-line form)
sed '/^\[mysqld\]/a max_connections = 500' my.cnf

# Print only the text between two markers
sed -n '/BEGIN CERTIFICATE/,/END CERTIFICATE/p' bundle.pem

# Replace across many files found by grep (preview with grep first)
grep -rl 'old_name' src/ | xargs sed -i 's/old_name/new_name/g'

# Trim trailing whitespace
sed -E 's/[[:space:]]+$//' file.txt
```

## awk

```bash
# Print columns 1 and 3, separated by a tab
awk '{print $1 "\t" $3}' file.txt

# Use a custom field separator
awk -F: '{print $1, $7}' /etc/passwd

# Sum a column
awk '{sum += $5} END {print sum}' data.txt

# Average of a column
awk '{s += $2; n++} END {if (n) print s / n}' data.txt

# Min and max of a column
awk 'NR == 1 {min = max = $1} {if ($1 < min) min = $1; if ($1 > max) max = $1} END {print min, max}' nums.txt

# Rows where column 3 is greater than 100
awk '$3 > 100' data.txt

# Group by column 1 and sum column 2
awk '{sum[$1] += $2} END {for (k in sum) print k, sum[k]}' data.txt | sort

# Print the last field of each line
awk '{print $NF}' file.txt

# Print lines longer than 120 characters
awk 'length > 120' file.txt

# Total size of files listed by ls -l, in MB
ls -l | awk '{s += $5} END {printf "%.1f MB\n", s / 1024 / 1024}'

# Requests per minute from an nginx log (timestamp in field 4)
awk '{print substr($4, 2, 17)}' access.log | sort | uniq -c
```

## JSON and YAML with jq and yq

```bash
# Pretty-print JSON
jq . data.json

# Get a field
jq -r '.name' package.json

# Select from an array
jq '.items[] | select(.status == "active") | .id' data.json

# Build new objects
jq '[.users[] | {name, email}]' users.json

# Count array items
jq '.items | length' data.json

# Convert a JSON array to CSV
jq -r '.[] | [.id, .name, .email] | @csv' users.json

# Keys of an object, sorted
jq 'keys' config.json

# Merge two JSON files (right wins)
jq -s '.[0] * .[1]' base.json override.json

# Pretty-print JSON from an API
curl -s https://api.github.com/repos/jqlang/jq | jq '{stars: .stargazers_count, license: .license.spdx_id}'

# Pretty-print JSON with Python when jq is missing
python3 -m json.tool data.json

# Read a value from YAML (mikefarah yq v4)
yq '.spec.replicas' deployment.yaml

# Edit YAML in place
yq -i '.spec.replicas = 3' deployment.yaml

# YAML to JSON
yq -o=json '.' config.yaml
```

## Processes

```bash
# Processes sorted by memory, top 10
ps aux --sort=-%mem | head -11                 # macOS: ps aux -m | head -11

# Processes sorted by CPU, top 10
ps aux --sort=-%cpu | head -11                 # macOS: ps aux -r | head -11

# Process tree
pstree -p                                      # or: ps -ef --forest (Linux)

# Find a process by name (shows PID and full command)
pgrep -af nginx                                # macOS: pgrep -lf nginx

# Graceful stop, then force if still running after 10 seconds
kill <pid>; sleep 10; kill -0 <pid> 2>/dev/null && kill -9 <pid>

# Kill all processes matching a name (check with pgrep first)
pkill -f 'python worker.py'

# What is a process doing? Open files, sockets, working directory
sudo lsof -p <pid>

# Which process has a file open
sudo lsof /var/log/syslog

# How long has a process been running
ps -o pid,etime,cmd -p <pid>                   # macOS: ps -o pid,etime,command -p <pid>

# Environment of a running process (Linux)
sudo tr '\0' '\n' < /proc/<pid>/environ

# Run a command that survives logout, logging output
nohup ./long-job.sh > job.log 2>&1 &

# Run with lower CPU and I/O priority
nice -n 19 ionice -c3 ./backup.sh              # ionice is Linux only

# Limit a command to 30 seconds
timeout 30s ./maybe-hangs.sh                   # macOS: brew install coreutils, then gtimeout

# Trace system calls of a running process (Linux)
sudo strace -f -p <pid> -e trace=network

# Show zombie processes
ps -eo pid,ppid,stat,cmd | awk '$3 ~ /^Z/'
```

## Memory and CPU

```bash
# Memory overview (Linux)
free -h

# Live view of system resources
top          # or htop / btop if installed

# CPU count
nproc                                          # macOS: sysctl -n hw.ncpu

# CPU model and details (Linux)
lscpu

# Load average and uptime
uptime

# Virtual memory, swap and CPU stats every 2 seconds
vmstat 2                                       # macOS: vm_stat 2

# Per-CPU usage every second (sysstat)
mpstat -P ALL 1

# Kernel messages, e.g. the OOM killer
sudo dmesg -T | grep -i -E 'oom|killed process'

# Drop the page cache (Linux, safe but temporarily slows I/O)
sync && echo 3 | sudo tee /proc/sys/vm/drop_caches

# Simple CPU stress for 10 seconds on one core
timeout 10 sh -c 'while :; do :; done'
```

## Networking

```bash
# Listening TCP and UDP ports with owning processes (Linux)
sudo ss -tulpn

# Same on macOS
sudo lsof -nP -iTCP -sTCP:LISTEN

# Which process uses port 8080
sudo lsof -i :8080

# All established connections
ss -tn state established

# Count connections per remote IP
ss -tn state established | awk 'NR > 1 {split($4, a, ":"); print a[1]}' | sort | uniq -c | sort -rn | head

# IP addresses of this machine
ip -br addr                                    # macOS: ifconfig | grep 'inet '

# Public IP address
curl -s https://ifconfig.me; echo

# Routing table and default gateway
ip route                                       # macOS: netstat -rn

# Test if a TCP port is open
nc -zv example.com 443

# Port scan a host you own (nmap)
nmap -sT -p 1-1024 <host>

# Trace the network path, with per-hop loss stats
mtr -rwc 10 example.com

# Capture HTTP traffic on port 80 (Ctrl+C to stop)
sudo tcpdump -i any -nn -A port 80

# Save a capture to open later in Wireshark
sudo tcpdump -i any -w capture.pcap port 443

# Bandwidth test between two machines (run iperf3 -s on the server)
iperf3 -c <server>

# Serve the current folder over HTTP on port 8000
python3 -m http.server 8000

# Quick TCP listener for debugging
nc -l 9000                                     # some netcat variants need: nc -l -p 9000

# ARP table and neighbors
ip neigh                                       # macOS: arp -a
```

## HTTP with curl

```bash
# Show only response headers
curl -sI https://example.com

# Follow redirects and show the final URL
curl -sL -o /dev/null -w '%{url_effective}\n' http://example.com

# Only the HTTP status code
curl -s -o /dev/null -w '%{http_code}\n' https://example.com

# Timing breakdown of a request
curl -s -o /dev/null -w 'dns %{time_namelookup}s\nconnect %{time_connect}s\ntls %{time_appconnect}s\nfirst byte %{time_starttransfer}s\ntotal %{time_total}s\n' https://example.com

# POST JSON
curl -s -X POST https://httpbin.org/post -H 'Content-Type: application/json' -d '{"name":"test"}'

# Newer curl (7.82+) shortcut for JSON
curl -s --json '{"name":"test"}' https://httpbin.org/post

# Send a bearer token from an environment variable (keeps it out of shell history)
curl -s -H "Authorization: Bearer $API_TOKEN" https://api.example.com/me

# Upload a file as multipart form data
curl -F 'file=@report.pdf' https://example.com/upload

# Download, resuming if interrupted
curl -C - -LO https://example.com/big.iso

# Test a site against a specific IP (before DNS switch)
curl -s --resolve example.com:443:203.0.113.10 https://example.com -o /dev/null -w '%{http_code}\n'

# Retry on failure
curl --retry 5 --retry-delay 2 -fsS https://example.com/health

# Check many URLs and print status codes
while read -r url; do printf '%s %s\n' "$(curl -s -o /dev/null -w '%{http_code}' "$url")" "$url"; done < urls.txt
```

## DNS

```bash
# A record, short answer
dig +short example.com

# Specific record types
dig +short MX example.com
dig +short TXT example.com
dig +short NS example.com
dig +short AAAA example.com

# Ask a specific resolver
dig @1.1.1.1 example.com

# Reverse lookup
dig +short -x 8.8.8.8

# Follow the full resolution path from the root servers
dig +trace example.com

# Check SPF and DMARC records
dig +short TXT example.com | grep spf
dig +short TXT _dmarc.example.com

# Which nameserver does the system use
resolvectl status                              # systemd-resolved; macOS: scutil --dns

# Flush the DNS cache
sudo resolvectl flush-caches                   # macOS: sudo dscacheutil -flushcache; sudo killall -HUP mDNSResponder
```

## TLS and certificates

```bash
# Show a server's certificate subject, issuer and validity dates
echo | openssl s_client -connect example.com:443 -servername example.com 2>/dev/null | openssl x509 -noout -subject -issuer -dates

# Days until a certificate expires (exit code 1 if it expires within 30 days)
echo | openssl s_client -connect example.com:443 -servername example.com 2>/dev/null | openssl x509 -noout -checkend $((30*24*3600))

# Show the Subject Alternative Names (OpenSSL 1.1.1+, not the LibreSSL bundled with macOS)
echo | openssl s_client -connect example.com:443 -servername example.com 2>/dev/null | openssl x509 -noout -ext subjectAltName

# Inspect a local certificate file
openssl x509 -in cert.pem -noout -text

# Check that a key matches a certificate (the two hashes must match)
openssl x509 -noout -pubkey -in cert.pem | openssl sha256
openssl pkey -pubout -in key.pem | openssl sha256

# Self-signed certificate for local testing, valid 365 days
openssl req -x509 -newkey rsa:2048 -nodes -keyout key.pem -out cert.pem -days 365 -subj '/CN=localhost'

# Test which TLS versions a server accepts
openssl s_client -connect example.com:443 -tls1_2 </dev/null 2>/dev/null | grep -E 'Protocol|Cipher'

# Random password or secret
openssl rand -base64 32

# SHA-256 checksum of a file
sha256sum file.iso                             # macOS: shasum -a 256 file.iso

# Verify a downloaded file against a checksum list
sha256sum -c SHA256SUMS --ignore-missing
```

## SSH and remote copy

```bash
# Generate a modern SSH key
ssh-keygen -t ed25519 -C "you@example.com"

# Install your public key on a server
ssh-copy-id user@host

# Run one command remotely
ssh user@host 'uptime && df -h /'

# Run a local script on a remote host
ssh user@host 'bash -s' < local-script.sh

# Local port forward: reach the remote's localhost:5432 at your localhost:5433
ssh -N -L 5433:localhost:5432 user@host

# Remote port forward: expose your local port 3000 on the server's port 8080
ssh -N -R 8080:localhost:3000 user@host

# SOCKS proxy through a server
ssh -N -D 1080 user@host

# Jump through a bastion host
ssh -J user@bastion user@internal-host

# Copy files with rsync over SSH, with progress
rsync -avz --progress ./site/ user@host:/var/www/site/

# Copy a file from a server
scp user@host:/var/log/app.log .

# Mount a remote folder locally (sshfs package)
sshfs user@host:/srv/data ~/mnt/data

# Show the fingerprint of a key
ssh-keygen -lf ~/.ssh/id_ed25519.pub

# Remove an old host key after a server was rebuilt
ssh-keygen -R host.example.com

# Keep connections alive (add to ~/.ssh/config)
# Host *
#   ServerAliveInterval 60
#   ServerAliveCountMax 3
```

## Users and permissions

```bash
# Who is logged in and what are they doing
w

# Recent logins
last -n 20

# Failed SSH logins (Debian/Ubuntu auth log)
sudo grep 'Failed password' /var/log/auth.log | awk '{print $(NF-3)}' | sort | uniq -c | sort -rn | head

# Failed SSH logins via the journal
sudo journalctl -u ssh --since today | grep -i 'failed'        # unit is sshd on RHEL/Fedora

# Add a user with a home directory and add them to sudo (Debian/Ubuntu)
sudo useradd -m -s /bin/bash alice && sudo usermod -aG sudo alice   # RHEL: group is wheel

# Groups of a user
id alice

# Standard permissions for a web root: directories 755, files 644
find /var/www/site -type d -exec chmod 755 {} +
find /var/www/site -type f -exec chmod 644 {} +

# Change owner recursively
sudo chown -R www-data:www-data /var/www/site

# Show permissions in octal
stat -c '%a %n' *                              # macOS: stat -f '%Lp %N' *

# Edit sudoers safely
sudo visudo

# Run a command as another user
sudo -u postgres psql

# Show file ACLs
getfacl file.txt
```

## systemd and logs

```bash
# Status of a service
systemctl status nginx

# Start, stop, restart, reload
sudo systemctl restart nginx
sudo systemctl reload nginx

# Enable at boot and start now
sudo systemctl enable --now nginx

# All failed units
systemctl --failed

# Follow a service's logs
journalctl -u nginx -f

# Logs since a time
journalctl -u nginx --since "1 hour ago"
journalctl --since "2026-12-01 09:00" --until "2026-12-01 10:00"

# Only errors and worse from the current boot
journalctl -p err -b

# Logs from the previous boot (after a crash)
journalctl -b -1 -e

# How much space the journal uses, and shrink it
journalctl --disk-usage
sudo journalctl --vacuum-time=14d

# Edit a unit with an override file instead of changing the original
sudo systemctl edit nginx

# Reload units after editing unit files
sudo systemctl daemon-reload

# List timers (systemd's cron)
systemctl list-timers

# What slowed down boot
systemd-analyze blame | head

# Follow several log files at once
tail -F /var/log/nginx/access.log /var/log/nginx/error.log

# Show cron jobs for the current user and system-wide
crontab -l; ls /etc/cron.d/
```

## Archives and compression

```bash
# Create a gzip tarball
tar -czf backup.tar.gz /etc/nginx

# Extract into a specific folder
tar -xzf backup.tar.gz -C /tmp/restore

# List contents without extracting
tar -tzf backup.tar.gz

# Better compression with zstd (fast) or xz (small)
tar --zstd -cf backup.tar.zst data/
tar -cJf backup.tar.xz data/

# Exclude folders
tar -czf src.tar.gz --exclude='node_modules' --exclude='.git' src/

# Extract a single file
tar -xzf backup.tar.gz etc/nginx/nginx.conf

# Zip a folder recursively, and unzip into a folder
zip -r site.zip site/
unzip site.zip -d site/

# Compress over SSH without creating a local file
tar -czf - /var/www | ssh user@backup 'cat > www-$(date +%F).tar.gz'

# Split a big file into 100 MB parts and join them back
split -b 100M big.iso part_
cat part_* > big.iso
```

## Git

```bash
# Compact, graphical history
git log --oneline --graph --decorate --all

# What changed in the last commit
git show --stat

# Undo the last commit but keep the changes staged
git reset --soft HEAD~1

# Discard local changes to a file
git restore path/to/file

# Unstage a file
git restore --staged path/to/file

# Amend the last commit message (only if not pushed yet)
git commit --amend -m "Better message"

# Stash including untracked files, then bring it back
git stash push -u -m "wip"
git stash pop

# Delete local branches already merged into main
git branch --merged main | grep -vE '^\*|main$' | xargs -r git branch -d   # macOS: drop -r

# Prune branches deleted on the remote
git fetch --prune

# Who changed each line of a file
git blame -w -C path/to/file

# Find the commit that introduced a string
git log -S 'functionName' --oneline

# Find the commit that broke something (binary search)
git bisect start; git bisect bad; git bisect good <good-commit>

# Files changed between two branches
git diff --name-only main...feature

# Commits per author
git shortlog -sn --no-merges

# Biggest files in history (useful before cleanup)
git rev-list --objects --all | git cat-file --batch-check='%(objecttype) %(objectname) %(objectsize) %(rest)' | awk '$1 == "blob"' | sort -k3 -n | tail -10

# Recover a "lost" commit after a bad reset
git reflog

# Work on two branches at once without stashing
git worktree add ../hotfix hotfix-branch

# Clean untracked files (preview with -n first)
git clean -n -d
git clean -f -d

# Tag a release and push the tag
git tag -a v1.2.0 -m "v1.2.0" && git push origin v1.2.0
```

## Docker

```bash
# Running containers with a compact format
docker ps --format 'table {{.Names}}\t{{.Image}}\t{{.Status}}\t{{.Ports}}'

# Shell into a running container
docker exec -it <container> sh

# Follow logs with timestamps, last 100 lines
docker logs -f --tail 100 -t <container>

# Live resource usage of all containers
docker stats --no-stream

# Disk usage by images, containers, volumes and build cache
docker system df

# Remove stopped containers, unused networks, dangling images and build cache
docker system prune

# Also remove all unused images (not just dangling) — be sure first
docker system prune -a

# Remove unused volumes (deletes data in them)
docker volume prune

# Stop all running containers
docker stop $(docker ps -q)

# IP address of a container
docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' <container>

# Environment variables of a container
docker inspect -f '{{range .Config.Env}}{{println .}}{{end}}' <container>

# Copy a file out of a container
docker cp <container>:/app/config.yml ./config.yml

# Run a throwaway container with the current folder mounted
docker run --rm -it -v "$PWD":/work -w /work python:3.13-slim bash

# Image layer sizes
docker history --no-trunc <image>

# Build for another CPU architecture
docker buildx build --platform linux/amd64 -t myapp:amd64 .

# Compose: start in background, follow logs, rebuild one service
docker compose up -d
docker compose logs -f api
docker compose up -d --build api

# Debug a container's network from the inside with common tools
docker run --rm -it --network container:<container> nicolaka/netshoot
```

## Kubernetes

```bash
# Pods in all namespaces that are not Running or Completed
kubectl get pods -A | grep -Ev 'Running|Completed'

# Pods with the most restarts
kubectl get pods -A --sort-by='.status.containerStatuses[0].restartCount' | tail

# Logs of the previous crashed container
kubectl logs <pod> --previous

# Logs from all pods of a deployment
kubectl logs -l app=api --tail=50 -f

# Shell into a pod
kubectl exec -it <pod> -- sh

# Forward a service port to your machine
kubectl port-forward svc/api 8080:80

# Events sorted by time (the first place to look when something is stuck)
kubectl get events -A --sort-by=.lastTimestamp | tail -20

# Resource usage (needs metrics-server)
kubectl top pods -A --sort-by=memory | head

# Restart a deployment
kubectl rollout restart deployment/api

# Watch a rollout and undo it if needed
kubectl rollout status deployment/api
kubectl rollout undo deployment/api

# Decode a secret value
kubectl get secret db -o jsonpath='{.data.password}' | base64 -d; echo

# All container images running in the cluster
kubectl get pods -A -o jsonpath='{range .items[*]}{range .spec.containers[*]}{.image}{"\n"}{end}{end}' | sort -u
```

## Dates and time

```bash
# ISO 8601 date and timestamp
date +%F                    # 2026-12-01
date -u +%Y-%m-%dT%H:%M:%SZ  # UTC timestamp

# Unix timestamp now
date +%s

# Unix timestamp to readable date
date -d @1767225600          # GNU; macOS: date -r 1767225600

# Yesterday's date
date -d yesterday +%F        # GNU; macOS: date -v-1d +%F

# Time a command
time ./build.sh

# Current time in another timezone
TZ=Asia/Kolkata date

# Check that the clock is synchronized (systemd)
timedatectl status
```

## Shell productivity

```bash
# Re-run the last command with sudo
sudo !!

# Reuse the last argument of the previous command
cd !$                         # or press Alt+. in Bash and Zsh

# Go back to the previous directory
cd -

# Run a command in another directory without changing yours
(cd /tmp && ls)

# Search history interactively
# Press Ctrl+R and type part of the command

# Edit a long command in your $EDITOR (Bash: Ctrl+X Ctrl+E)

# Run a command on many hosts in parallel (GNU parallel)
parallel -j 10 ssh {} uptime ::: web1 web2 web3

# Parallelize with xargs: 4 jobs at a time
find . -name '*.png' -print0 | xargs -0 -P 4 -n 1 optipng

# Repeat a command until it succeeds
until curl -fs http://localhost:8080/health; do sleep 2; done

# Run something every 5 seconds forever
while true; do date; sleep 5; done

# Save output to a file and still see it
./deploy.sh 2>&1 | tee deploy.log

# Redirect stdout and stderr to different files
./job.sh > out.log 2> err.log

# Exit a script on any error, unset variable or failed pipe
set -euo pipefail

# Make a script's directory the working directory
cd "$(dirname "$0")"

# Check if a command exists
command -v jq >/dev/null || echo "please install jq"

# Keep a session alive after disconnecting (tmux)
tmux new -s work              # detach with Ctrl+b d, reattach: tmux attach -t work

# Measure the size of a command's output
./generate.sh | wc -c
```

## Random and handy

```bash
# Generate a UUID
uuidgen

# Random 20-character alphanumeric string
LC_ALL=C tr -dc 'A-Za-z0-9' < /dev/urandom | head -c 20; echo

# Base64 encode and decode
echo -n 'hello' | base64
echo 'aGVsbG8=' | base64 -d                   # older macOS: base64 -D

# URL-encode a string with Python
python3 -c 'import sys, urllib.parse; print(urllib.parse.quote(sys.argv[1]))' 'a b&c'

# Calculator
echo '2^20' | bc

# Convert epoch milliseconds in JSON logs to readable times (GNU date)
jq -r '.ts' log.json | while read -r ms; do date -d @"$((ms / 1000))"; done

# Show the weather in a terminal
curl -s 'wttr.in/?format=3'

# Show what a command will expand to before running it
echo rm -- *.tmp

# Send yourself a desktop notification when a long job finishes (Linux)
./long-job.sh; notify-send "Job finished with code $?"
```

## Safety checklist for destructive commands

Before running anything that deletes, overwrites or changes permissions in bulk:

1. **Preview.** Replace the action with a listing (`find ... -print` instead of `-delete`, `rsync -n`, `git clean -n`, `echo` in front of `rm`).
2. **Scope.** Use absolute paths and `-xdev` so `find` does not cross into other filesystems; never run `rm -rf "$DIR/"*` without checking that `$DIR` is set (`${DIR:?}` makes the shell abort if it is empty).
3. **Back up.** `cp -a` the target or snapshot the volume first.
4. **Least privilege.** Do not reach for `sudo` unless the read-only version said you need it.
5. **Production.** Run on one host first, watch it, then roll out.

```bash
# Abort if DIR is empty or unset instead of deleting from /
rm -rf -- "${DIR:?}/"*
```

## FAQ

**Why does this command work on Linux but not on my Mac?**
macOS ships BSD versions of core tools and an older Bash. The usual culprits are `sed -i` (use `sed -i ''` or `sed -i.bak`), `date -d`, `stat -c`, `find -printf`, `readlink -f` and `xargs -r`. Install GNU tools with Homebrew (`brew install coreutils findutils gnu-sed grep`) and call them as `gsed`, `gdate` and so on.

**How do I find what is using all my disk space?**
Start with `df -h` to find the full filesystem, then `du -xh --max-depth=1 / | sort -rh | head` and drill down. If `du` and `df` disagree, look for deleted-but-open files with `lsof +L1`. Check `df -i` for inode exhaustion.

**How do I find which process is using a port?**
`sudo ss -tulpn | grep :8080` on Linux, or `sudo lsof -nP -i :8080` on Linux and macOS.

**How do I safely delete many files?**
Run the `find` command without `-delete` first and read the list, scope it with absolute paths and `-xdev`, then add `-delete`. See the [safety checklist](#safety-checklist-for-destructive-commands).

**Should I learn awk or just use Python?**
Learn enough awk to print columns, filter rows and sum values: it covers most log and CSV one-liners. Switch to Python when you need real CSV parsing, JSON handling or more than a few lines of logic.

**What is the difference between `ss` and `netstat`?**
`netstat` comes from the older net-tools package and is deprecated on most Linux distributions. `ss` is its faster replacement from iproute2. On macOS, `netstat` and `lsof` are still the standard tools.

**How do I keep a command running after I log out?**
Use `tmux` or `screen` for interactive work, `nohup cmd &` for a quick background job, or a systemd service or timer for anything that should survive reboots.

## Where to go next

- Look up any command quickly with [tldr pages](https://tldr.sh/) or read the full manual with `man <command>`.
- Paste a command into [explainshell](https://explainshell.com/) to see what every flag does.
- Lint your scripts with [ShellCheck](https://www.shellcheck.net/).
- Read the [GNU Bash manual](https://www.gnu.org/software/bash/manual/) and the [GNU Awk user's guide](https://www.gnu.org/software/gawk/manual/).
- Learn [jq](https://jqlang.org/manual/) properly; it pays off quickly.
- Practice on a throwaway VM or container before running destructive commands on servers.

## Contributing

PRs are welcome. For each new one-liner:

- Keep it on one line (or one short pipeline) with a comment saying what it does.
- Test it on Linux, and note the macOS equivalent if the flags differ.
- Mark anything destructive and show a preview form first.
- Keep entries accurate; prefer standard tools over obscure ones.

## License

Content is licensed under [CC BY 4.0](LICENSE).

If this helped you, a star helps others find it.

## More free resources
Part of the [Ralpberry Labs](https://github.com/Ralpberry-Labs) open-source collection. See also [Top 100 Open Source](https://github.com/Ralpberry-Labs/top-100-oss).
