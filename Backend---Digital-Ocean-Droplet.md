# Frequent Problems and Solutions

## 1. Droplet disk space is full
* This should not occur so often anymore because I've limited the size of [journald](https://askubuntu.com/questions/1238214/big-var-log-journal) and limited pm2's log size using `pm2 install pm2-logrotate`.
* Symptoms
    1. Github Actions Runner is offline on Github dashboard even though the droplet is definitely running.
    2. Push to master doesn't get deployed to production.
* If this does occur again, do `journalctl --vacuum-time=10d` to clear all logs except the most recent 10 days.