# Changelog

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
