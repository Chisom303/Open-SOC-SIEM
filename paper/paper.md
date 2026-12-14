---
title: 'Open SOC SIEM: Browser-based investigation labs for SOC and AI security training'
tags:
  - cybersecurity education
  - security operations
  - log analysis
  - AI security
  - MITRE ATT&CK
  - MITRE ATLAS
  - JavaScript
  - Python
authors:
  - name: Chisom Alozie
    orcid: 0009-0000-0309-3650
    affiliation: 1
affiliations:
  - name: University of the Cumberlands, Williamsburg, Kentucky, United States
    index: 1
date: 23 November 2026
bibliography: paper.bib
---

# Summary

Open SOC SIEM is an open-source teaching tool in which learners investigate security logs inside a web browser. Its Log Analyzer reads Linux, Apache, Nginx, Windows Security, Sysmon, firewall, DNS, JSON-lines, and CSV logs and flags suspicious activity with 30 built-in rule families. Each finding states what happened, why it matters, and what an analyst should check next, and each finding links to the matching technique in MITRE ATT&CK [@attack] or MITRE ATLAS [@atlas]. Instructors can add their own detection rules and turn any set of logs into a graded lab file without writing code. Files are read by the browser and are never uploaded, so the tool runs offline and needs no server or account. The release also contains an Attack Simulator with nine scripted scenarios, a teaching guide, a labeled dataset of 340 synthetic events, and a Jupyter notebook that reproduces the baseline evaluation [@alozie2026].

# Statement of need

Cyber ranges and security testbeds give learners realistic environments for practicing security tasks. Yamin et al. [-@yamin2020] reviewed 100 articles on cyber ranges and testbeds, Chouliaras et al. [-@chouliaras2021] surveyed ten cyber ranges built for education, training, and research, and Mayer et al. [-@mayer2026] analyzed the technologies reported in cyber range and testbed studies published from 2020 onward. For a first course in security operations, the learning goal is usually interpretation of evidence rather than deployment. Students need to read raw events, link a finding to the events that support it, and separate an attempted attack from a confirmed one. Infrastructure that takes a full class session to configure delays that goal.

Existing tools cover parts of this need. Wazuh [@wazuh] and Security Onion [@securityonion] are production platforms designed to run on dedicated servers, and they suit courses in which deploying and tuning a monitoring stack is the skill being taught. Hayabusa [@hayabusa] shows that offline analysis and timeline generation for Windows event logs are established practice, although it provides no instructor questions or student feedback. LetsDefend [@letsdefend] offers browser-based SOC training with simulated investigations, but instructors cannot package their own logs into a portable lab for their own course.

AI agents that read documents and call tools add incident types that most SOC training material does not yet cover. MITRE announced in October 2026 that ATT&CK Enterprise will add a platform for AI-enabled systems, developed partly from ATLAS and covering techniques such as prompt injection [@mitre2026]. Students therefore need practice with agent logs next to conventional host and web logs. Open SOC SIEM includes agent log samples that show indirect prompt injection followed by an outbound data transfer, and its simulator adds federated learning poisoning.

Among the tools reviewed here, none lets an instructor turn their own logs, including logs from AI agents, into a graded investigation lab that students open in a browser without installing anything. Open SOC SIEM is built to close that gap, and each design choice answers one limitation above. Running entirely in the browser removes the dedicated server that Wazuh and Security Onion require, and once the files are downloaded to a computer, the tool works with no internet connection, so rural and low-connectivity schools can use it. Plain-language explanations and graded questions add the instruction and feedback that forensic tools such as Hayabusa leave out. Portable lab files built from an instructor's own logs replace the fixed, hosted content of platforms such as LetsDefend. Agent logs placed beside host and web logs give students practice with the AI incidents that MITRE is adding to ATT&CK.

# Functionality

Learners start from a homepage with two actions. The first action, "Try a sample investigation," opens the Log Analyzer with sample Linux, web server, AI agent, Windows, Sysmon, firewall, and DNS logs already loaded. Learners work through a timeline, charts, and the list of findings. Challenge mode hides the findings until learners record their own conclusions. Reports download as HTML, Markdown, or CSV files.

Instructors choose "Build a classroom lab." The instructor tools accept text-match rules and threshold rules, such as five failed logins from one address within two minutes, together with a severity, a technique identifier, and the explanation students will see. Instructors write questions or generate suggested questions from the findings, and then export a single lab file. Students open the lab, receive feedback on each answer, and download their responses for submission. Answers are stored as hashes, which keeps the key out of plain view but is not cryptographic protection.

Researchers can reproduce the evaluation with the notebook. The notebook generates the labeled dataset from a fixed seed (340 events, 51 malicious, 16 attack episodes) and tests five transparent baseline rules, which reach a precision of 0.96, a recall of 0.88, and an F1 score of 0.92. Its failure analysis shows where the rules break. One slow brute-force episode escapes the 60-second window, and a small median absolute deviation produces two false alarms on honest federated updates. These failures become discussion material in the labs. All data is synthetic and was generated by the author, so the scores describe rule behavior on this dataset and are not a benchmark of real-world detection.

# Learning objectives and instructional design

Students who complete the labs should be able to identify evidence of an attack in raw logs, map a finding to an ATT&CK or ATLAS technique, distinguish an attempted action from a confirmed outcome, and evaluate a detection rule with precision and recall. The repository's teaching guide contains a 50-minute lecture plan, six hands-on labs, discussion questions, and an instructor answer key. Each lab moves from guided observation to independent judgment: students follow explained findings, answer questions with the findings hidden, and then adjust a rule and measure the effect.

# Experience of use

Open SOC SIEM has been reviewed by a research assistant lecturer, and as of November 2026 it is being shared with cybersecurity instructors for feedback. Formal classroom evaluation is the next step. The planned evaluation includes interviews with instructors, a usability test with non-technical learners, and a rubric that scores whether students cite relevant evidence, separate attempted actions from confirmed outcomes, and state the uncertainty that remains. Learner performance and instructor preparation time will be compared with each instructor's usual teaching workflow. The hosted pages record anonymous visit counts and never collect log contents.

# Story of the project

Version 1 of the project, released as Open-Clinic-SRA, was a single-page simulation of attacks on a clinic network that included AI agents reading patient records. Feedback from a professor raised a direct question: why would an instructor use this instead of Wazuh or Security Onion? The project moved its focus from the simulator to the instructor workflow, added the Log Analyzer and the lab builder, and placed the investigation of real log files at the center of the homepage.

# Acknowledgements

Claude (Anthropic) assisted the author with software development and documentation drafts. The author reviewed and edited all content and is responsible for it.

# References
