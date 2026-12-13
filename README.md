# server-stats

A Bash script that prints a health snapshot of a Linux server, for a first look during troubleshooting.

## What it reports

| Area | Detail |
|---|---|
| System | OS, uptime, load average |
| CPU | Usage over a 1 second sample from `/proc/stat` |
| Memory and disk | Used, free and percentage used |
| Processes | Top 5 by CPU and top 5 by memory |
| Security signals | Logged-in users, failed SSH password attempts |

## Run it

```bash
chmod +x server-stats.sh
./server-stats.sh        # use sudo to read the SSH auth log
```

Needs Bash, `procps` and GNU coreutils, which most Linux distributions include.

Built for the [roadmap.sh Server Stats project](https://roadmap.sh/projects/server-stats).
