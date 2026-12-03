# Ubuntu SOC – APT Investigation

## Project Overview
This project focuses on investigating suspicious activities in an Ubuntu SOC lab environment using APT event logs and basic Linux commands.

## 1. Investigation Findings

The investigation identified the following suspicious activities:

- Multiple failed login attempts for user Alice.
- Successful administrator login from the same suspicious source IP.
- Creation of a scheduled task named System Update.
- Unusual external network connection.
- Large outbound data transfer.

## 2. Incident Timeline

| Time | Event |
|---|---|
| 09:00 | Successful login for Alice from 192.168.1.10 |
| 09:05 | Multiple failed login attempts from 192.168.1.50 |
| 09:08 | Successful administrator login from 192.168.1.50 |
| 09:12 | Scheduled task System Update created |
| 09:18 | Unusual external connection to 203.0.113.2 |
| 09:22 | Large outbound data transfer detected |
| 09:25 | Administrator logout recorded |

## 3. Security Analysis

Repeated login failures followed by successful administrator access may indicate unauthorised access. The scheduled task and unusual outbound network activity require further investigation.

## 4. Recommendations

- Use strong passwords and multi-factor authentication.
- Monitor failed login attempts.
- Review scheduled tasks regularly.
- Monitor unusual outbound network traffic.
- Maintain and regularly analyse system logs.

## 5. Tools Used

- Ubuntu Linux
- Linux Terminal
- Nano Text Editor
- APT Event Logs
- Basic Linux Log Analysis Commands

## 6. Conclusion

The investigation identified suspicious activities that could indicate potential APT behaviour. Log monitoring and timely incident response are essential for improving system security.

## 7. Project Structure

```text
Ubuntu-SOC-APT-Investigation/
├── APT-Investigation-Report.txt
├── logs/
│   └── APT-events.log
├── APT-
