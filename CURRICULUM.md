# 12-Week Beginner Cybersecurity Mastery Curriculum

Pace: about 1 to 2 hours a day, 5 days a week. Every lab runs on your own machine or on a platform that explicitly allows testing. Never point a tool at a system you don't own or have written permission to test.

| Week | Theme | Outcome | Repo folder |
|------|-------|---------|-------------|
| 1 | How the internet works | Explain IP addresses, DNS and HTTP in plain English and inspect a real request | 01-fundamentals |
| 2 | Networking in depth | Read TCP/UDP, ports and a packet capture in Wireshark | 01-fundamentals |
| 3 | Linux and the command line | Move around, manage files, permissions and processes without a GUI | 01-fundamentals |
| 4 | Security core ideas | Use the CIA triad, threat vs vulnerability vs risk, and basic threat modelling | 01-fundamentals |
| 5 | Crypto and authentication | Know hashing vs encryption, TLS basics, password storage, MFA | 01-fundamentals |
| 6 | Web security basics | Recognise the OWASP Top 10 using deliberately vulnerable apps run locally | 02-labs |
| 7 | Recon and scanning | Run Nmap against your own lab and interpret the output | 03-tools |
| 8 | Logs and detection | Read system and web logs, build a small SIEM view | 03-tools |
| 9 | Endpoint and malware basics | Understand persistence and static analysis concepts, using a sandbox | 02-labs |
| 10 | Incident response and threat intel | Follow the IR lifecycle and map activity to MITRE ATT&CK | 04-threat-intel |
| 11 | Cloud and identity | Understand IAM, shared responsibility and common misconfigurations | 01-fundamentals |
| 12 | Capstone | Build and document one end-to-end home lab write-up | 02-labs |

## Weekly rhythm

- Day 1: concepts, short notes in your own words
- Day 2: concepts continued, flashcard review
- Day 3: hands-on lab
- Day 4: hands-on lab plus a tool
- Day 5: write up what you did, commit it, update HANDOFF.md

## Rules for the repo

- Notes go in 01-fundamentals, lab write-ups in 02-labs, tool cheat sheets in 03-tools, threat intel and ATT&CK mappings in 04-threat-intel.
- One file per day, named `week-NN-day-N.md`.
- Write notes in your own words. If you can't explain it simply, you haven't learned it yet.
- Never commit credentials, API keys or real personal data.
