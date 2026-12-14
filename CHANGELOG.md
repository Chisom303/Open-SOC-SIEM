# Changelog

## 2.4 (2026-12-14)

More log sources, so learners can investigate the way a SOC does: across Windows, network and DNS data, not only Linux and web servers.

- **Windows Security and System events.** The Log Analyzer reads Windows events exported as JSON lines or CSV (from PowerShell, Winlogbeat or Elastic), and explains each event ID in plain language. New rules: Remote Desktop logon from the internet (T1021.001), account added to an administrators group (T1098), event log cleared (T1070.001), new service installed (T1543.003) and scheduled task created (T1053.005). Windows failed and successful logons now feed the existing brute-force, success-after-failure and new-account rules.
- **Sysmon.** New rules: Office document starting a command shell (T1204.002), built-in Windows tools used to download files (T1105), password theft from LSASS memory (T1003.001) and script engines connecting to the internet (T1071.001).
- **Firewall logs** (Linux UFW and iptables, pfSense, Windows Firewall). New rules: port scanning, meaning many ports probed on one host, rated higher when the scan comes from inside the network (T1046), and outbound connections on ports used by attack tools such as 4444 (T1571). Port-scan thresholds can be tuned.
- **DNS logs** (dnsmasq, BIND query logs, Zeek dns.log, Sysmon event 22). New rules: DNS tunneling (T1071.004), random-looking domains from domain generation algorithms (T1568.002) and regular beaconing (T1071.004).
- **Multi-source incident sample.** One intrusion recorded across four logs, from a malicious Word document to a cleared Security log, for students to rebuild as a timeline. New Lab 6 in the teaching guide, with answers in the instructor key.
- **Tuning lab.** The busy-server sample adds a backup program that checks for updates every five minutes, a realistic beaconing false alarm. Trusted sources now accept domain names, and the port-scan and DNS rules respect them.
- **Normalization view and Sigma export** cover the new fields (event code, process, parent process, command line, destination, DNS query) and the new rules. Sigma output: 38 rules, all parsed without errors by pySigma.
- Citations now use the project DOI 10.5281/zenodo.24433064, which covers all versions and always opens the latest release, so the DOI no longer changes with each version.
- The homepage, README and paper no longer mention USB drives; offline use is described as downloading the files once.
- Built-in rule families: 16 to 30. Sample logs: 4 to 8 files (1,096 events). Teaching guide: new Lab 6.

## 2.3 (2026-11-30)

Changes driven by feedback from instructors and SOC practitioners.

- **Noisy sample logs.** A new "Busy server (normal noise)" sample adds activity that looks suspicious but is normal: a nightly backup job, an authorized internal vulnerability scan, routine patching, and a service account still using an expired password. Challenge mode now tests real judgment. Suggested by a SOC practitioner in LinkedIn feedback.
- **Tuning lab for alert fatigue.** Under "Tune the detection rules", the Log Analyzer now shows how many alerts the current settings produce, how many are false alarms and how many attacks are missed (using the known ground truth of the sample logs), with a challenge to reach zero of both.
- **Trusted sources.** Instructors and learners can list IP addresses or users that the brute-force and web-scanning rules skip, to practise suppression.
- **Normalization view.** Clicking any event shows the raw log line beside its normalized fields, named after the Elastic Common Schema.
- **Sigma export.** "Detection rules (Sigma)" downloads every built-in and custom rule as Sigma YAML. Threshold rules are exported as Sigma correlation rules, using the thresholds currently set. Suggested by a SOC practitioner in LinkedIn feedback.
- **Three new AI-agent attacks**, in both the Attack Simulator and the sample logs, each with a Log Analyzer rule: tool misuse (MITRE ATLAS AML.T0053, AI Agent Tool Invocation), privilege escalation through a configuration change (AML.T0081, Modify AI Agent Configuration) and memory poisoning (AML.T0080.000, AI Agent Context Poisoning: Memory). The simulator's ATLAS map also adds AML.T0086, Exfiltration via AI Agent Tool Invocation.
- **Clickable MITRE tiles.** Each ATT&CK and ATLAS tile in the simulator explains its tactic or technique in plain language and lists the alerts mapped to it.
- **Fix.** Log lines such as "session closed for user svc_backup" now record the user correctly.
- Built-in rule families: 13 to 16. Simulator scenarios: 6 to 9. Teaching guide: new Labs 4 and 5.

## 2.2 (2026-11-23)

- License changed to Apache 2.0, new homepage, offline use documented, medical-blue theme.
