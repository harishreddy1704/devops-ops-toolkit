# Failure log

Faults I caused or hit, how I diagnosed them, and how I'd prevent them. Newest first.
Entries marked (lab) were reproduced on my own RHEL 9.8 VM.

---

### 2026-12-06: Process killed by OOM in a memory-limited cgroup (lab)
- **Symptom:** a process exited after a few seconds with only "Killed" and no application error.
- **Found by:** `dmesg -T | grep -iE 'oom|killed process'` showed "Memory cgroup out of memory: Killed process 5827 (tail)" with anon-rss about 204 MB. `constraint=CONSTRAINT_MEMCG` and the `oom_memcg` path showed the cgroup's 200M limit was hit, not system RAM.
- **Fix:** none needed in the lab (the limit did its job). In production I'd find out why usage grew (leak or wrong sizing) before raising the limit.
- **Prevention:** set memory requests and limits from measured usage, alert on usage approaching the limit and on OOM-kill events, and load-test before release.

---

### 2026-12-06: CPU saturation from runaway processes (lab)

- **Symptom:** load average hit 8.16, 5.00, 2.31 on a 2-core VM (about 4x capacity), 0% idle, 0% I/O wait; the system became sluggish.
- **Found by:** `uptime` showed load far above `nproc` (2); `top` showed all CPU in us/sy with wa at 0, so it was CPU-bound, not disk; `ps aux --sort=-%cpu` showed 8 `yes` processes; `ps -o pid,ppid,etime,cmd -C yes` showed they shared parent bash (PID 3349) and the same start time, so they came from one shell loop, not a service or cron job.
- **Fix:** `pkill yes`. Load fell within minutes (1-minute average 1.36 while the 5- and 15-minute averages still showed the earlier spike).
- **Prevention:** alert on load per core (not raw load), set CPU limits on workloads (systemd `CPUQuota` or container limits), and find out who or what spawned the processes before assuming a single kill solves it.

### CPU saturation from runaway processes (lab)
- **Symptom:** load average hit 8.16, 5.00, 2.31 on a 2-core VM (about 4x capacity), 0% idle, 0% I/O wait; the system became sluggish.
- **Found by:** `uptime` showed load far above `nproc` (2); `top` showed all CPU in us/sy with wa at 0, so it was CPU-bound, not disk; `ps aux --sort=-%cpu` showed 8 `yes` processes; `ps -o pid,ppid,etime,cmd -C yes` showed they shared parent bash (PID 3349) and the same start time, so they came from one shell loop, not a service or cron job.
- **Fix:** `pkill yes`. Load fell within minutes (1-minute average 1.36 while the 5- and 15-minute averages still showed the earlier spike).
- **Prevention:** alert on load per core (not raw load), set CPU limits on workloads (systemd `CPUQuota` or container limits), and find out who or what spawned the processes before assuming a single kill solves it.

### 2026-12-07: Filesystem full, "No space left on device" (lab)
- **Symptom:** a write failed with "No space left on device" and the filesystem could take no more data.
- **Found by:** `df -h` showed /dev/loop0 at 100% (436M used, 728K available), so the problem was space, not a missing mount. `du -xh --max-depth=1 /mnt/lab` showed 407M of files, and `ls -lh` identified the single large file. The ~29M difference between df and du was filesystem overhead, not hidden data.
- **Fix:** deleted the large file and confirmed with `df -h` that the space came back.
- **Prevention:** alert on disk usage at around 80% (not at 100%), rotate and cap logs, put growing data (logs, uploads) on their own volume, and check `df -i` as well, since inode exhaustion gives the same error.

### 2026-12-10: Firewall blocking a healthy web server (lab)
- **Symptom:** nginx page hung and never loaded from outside the VM, while the service was running.
- **Found by:** `systemctl status` showed active, `ss -tulpn` showed nginx listening on 0.0.0.0:80, and a local curl returned 200, so the service was fine. `firewall-cmd --list-all` showed services `cockpit dhcpv6-client ssh` with no `http`. A hang (not "refused") pointed at the network path.
- **Fix:** `firewall-cmd --permanent --add-service=http`, then `firewall-cmd --reload`; the page loaded.
- **Prevention:** manage firewall and security-group rules as code, test reachability from outside as part of every deployment, and open only the ports that are needed.

---

### 2026-12-10: Permission denied causing HTTP 403 (lab)
- **Symptom:** a web page returned `403 Forbidden`.
- **Found by:** `curl -i` showed the 403 but not the reason. `/var/log/nginx/error.log` showed `Permission denied` for the file. `ls -l` showed permissions had been removed with `chmod 000`.
- **Fix:** `chmod 644` on the file; the next request returned 200.
- **Prevention:** deploy files with correct ownership and modes from a pipeline, and on RHEL also check parent-directory execute bits and SELinux labels (`ls -Z`, `restorecon`).

---

### 2026-12-10: Invalid nginx config; reload kept the site up, restart caused an outage (lab)
- **Symptom:** after adding a config file with a missing semicolon, `reload` reported failure but the site kept serving; `restart` then took it down with "Connection refused".
- **Found by:** `nginx -t` reported `unexpected "}"` in `broken.conf:1` and `test failed`. `error.log` and `journalctl -u nginx` showed the same error. The real mistake was the missing `;` just before the reported spot.
- **Fix:** removed the broken file, `nginx -t` passed, restarted the service, and `curl` returned 200.
- **Prevention:** always run `nginx -t` before `reload`, use `reload` instead of `restart` for config changes, and validate configs in the CI/CD pipeline before they reach a server.

---

### 2026-12-10: Web service stopped; connection refused (lab)
- **Symptom:** `curl` to the site failed immediately with "Connection refused".
- **Found by:** `ss -tulpn | grep :80` printed nothing, `systemctl status nginx` showed `inactive (dead)`, and the journal showed the stop. A fast refusal meant the host was reachable but nothing was listening.
- **Fix:** `systemctl start nginx`; `curl` returned 200 OK.
- **Prevention:** monitor the service and the port with alerts, use systemd `Restart=on-failure`, and run health checks that page someone when they fail.