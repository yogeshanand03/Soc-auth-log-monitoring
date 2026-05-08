# SOC Auth Log Monitoring

Mini SOC project using Ubuntu Linux.

## What I Did
- Monitored auth.log
- Detected failed password attempts
- Used grep, tail, awk, ps commands
- Practiced SOC investigation basics

## Commands Used

grep "failure" /var/log/auth.log

tail -f /var/log/auth.log

ps awc
