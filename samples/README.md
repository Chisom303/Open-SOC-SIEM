# Sample logs for the Open SOC SIEM Log Analyzer

Practice files with planted attacks. All IP addresses come from the reserved documentation ranges (RFC 5737) or private ranges, and all hosts and users are invented.

| File | Format | What's hidden in it |
|---|---|---|
| `auth.log` | Linux auth log | A brute-force attack that succeeds, a refused sudo attempt, a new account created by the attacker, and a username-enumeration run from a second address |
| `access.log` | Nginx/Apache combined log | A wordlist scan with an exposed `.env` file, plus SQL injection, script injection and path traversal attempts from a tool that names itself |
| `agent.jsonl` | JSON lines from an AI agent | An indirect prompt injection hidden in a fetched web page, the agent's attempt to send data out, and a direct jailbreak attempt in chat |
| `busy-server.log` | Linux syslog | Normal activity that looks suspicious: a nightly backup job, an authorized vulnerability scan, an expired service-account password and a backup program that checks for updates every five minutes. Use it to practise tuning |
| `windows-security.jsonl` | Windows Security and System events (JSON lines) | Part of the multi-source incident: a Remote Desktop logon from the internet, password guessing against a file server, a successful logon, a backdoor administrator account, a malicious service and a cleared Security log |
| `sysmon.jsonl` | Sysmon events (JSON lines) | Part of the multi-source incident: a Word document starting encoded PowerShell, a certutil download, a connection to the attacker's server and password theft from LSASS |
| `firewall.log` | Linux UFW firewall log | Part of the multi-source incident: an outbound connection on port 4444 and an internal port scan, mixed with internet scanning noise |
| `dns.log` | dnsmasq query log | Part of the multi-source incident: random-looking domain lookups, DNS tunneling and regular check-ins to the attacker's domain |

The four incident files tell one story; load them together. Their syslog-style lines (firewall and DNS) carry no time zone and were written in UTC, while the Windows files use UTC timestamps. If your computer is set to another time zone, the firewall and DNS times will look shifted against the Windows events; the **Multi-source incident** button inside the Log Analyzer does not have this problem.

Open `analyzer.html`, click **Choose files**, and pick one or more of these. Try **Challenge mode** first and see how many you can find before revealing the answers.

## Example lab file

`example-lab.json` is a ready-made lab built from the first three sample logs, with two custom rules and eight questions. Open `analyzer.html`, click **Open a lab file**, and choose it to see the student view.
