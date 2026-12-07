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