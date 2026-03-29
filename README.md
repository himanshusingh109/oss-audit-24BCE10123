# oss-audit-24BCE10123

This is my Open Source Software lab repo for auditing **Git** on **Ubuntu 24.04 (WSL2)**.

I’m **Himanshu Singh** (`himanshu`, reg no `24BCE10123`). I created a few basic shell scripts to pull system information, check package details, audit directories, and analyze log files.

## What’s inside

- `script1.sh` - System Identity Report (kernel, distro, uptime, etc.)
- `script2.sh` - FOSS Package Inspector for `git`
- `script3.sh` - Disk and Permission Auditor for common folders
- `script4.sh` - Log file analyzer (counts keyword matches)
- `script5.sh` - Open Source Manifesto Generator (interactive)
- `manifesto_himanshu.txt` - Example output from the manifesto generator

## How to run the scripts

From the repo directory (`/home/himanshu/oss-audit-24BCE10123`):

1. Make them executable (one-time):
   - `chmod +x script1.sh script2.sh script3.sh script4.sh script5.sh`

2. Run them:
   - `./script1.sh`
   - `./script2.sh`
   - `./script3.sh`
   - `sudo ./script4.sh /var/log/syslog error`
     - If no keyword is given, it defaults to `error`
   - `./script5.sh`
     - It asks questions and generates `manifesto_<username>.txt`

## Notes

- Ubuntu uses `dpkg`, so I used it instead of `rpm`
- `script4.sh` requires `sudo` for accessing `/var/log/syslog`
- If `lsb_release` is missing, install it using:
  - `sudo apt install lsb-release`