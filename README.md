🛡️ Detection Engineering Lab
![Python](https://img.shields.io/badge/Python-3.10%2B-blue)
![Flask](https://img.shields.io/badge/Flask-3.0-black)
![MySQL](https://img.shields.io/badge/MariaDB-MySQL-orange)
![YARA](https://img.shields.io/badge/YARA-pattern%20matching-red)
![License](https://img.shields.io/badge/License-MIT-green)
A self-contained detection engineering pipeline: YARA-based static
pattern matching, a MySQL-backed alert store, and a Flask dashboard for
triaging what it finds — modeling the same match → alert → triage
workflow used in real SOC/SIEM tooling, scoped down to a learning
project you can run entirely on your own machine.
> Built to practice the actual skill blue-team/detection roles hire for:
> writing and tuning detections, then triaging what they surface —
> not generating or running anything malicious.
---
🎯 What it does
Scan — upload a file or paste log text
Match — static YARA pattern matching against a rule set (no execution, ever)
Store — matches land in MySQL as hash + metadata, never raw payload content
Alert — each match becomes a triageable alert on the dashboard
Triage — mark alerts `confirmed`, `false_positive`, or `triaged`, with analyst notes
```
 Sample in → YARA match → MySQL record → Dashboard alert → Analyst triage
```
🖥️ Dashboard
(Add a screenshot here once you've run it — `dashboard.png` showing the
stat cards, charts, and alert feed makes this section land a lot better.)
🏗️ Architecture
```
Kali Linux host
 ├── MariaDB (detection_lab database)
 │     ├── rules          — YARA rule metadata + source
 │     ├── samples        — hash + metadata only (no raw payload blobs)
 │     ├── rule_matches   — which rule hit which sample
 │     ├── alerts         — triage workflow: new → triaged → confirmed/false_positive
 │     └── scan_runs      — audit trail
 │
 └── Flask app (backend/)
       ├── scanner.py     — compiles rules/*.yar, runs yara.match(), writes DB rows
       ├── app.py         — routes: dashboard, rules, upload, alert triage, /api/stats
       └── templates/     — dashboard UI (Chart.js)
```
Design choice worth calling out: samples are stored as a SHA-256
hash + metadata only — never raw executable bytes — and all scanning
is static pattern matching via `yara-python`. The app never executes,
decodes-and-runs, or interprets sample content, by design, so it's safe
to run against untrusted-looking input.
🚀 Quick start
```bash
git clone https://github.com/<you>/detection-engineering-lab.git
cd detection-engineering-lab
chmod +x 00_install.sh 01_create_database.sh

./00_install.sh              # MariaDB, YARA, Python deps (venv)
./01_create_database.sh      # creates DB + loads schema.sql

cd backend
cp .env.example .env         # set your DB password + a random FLASK_SECRET
source ../venv/bin/activate
python app.py
```
Visit http://127.0.0.1:5000
Then: Scan Sample → upload `sample_logs/test_auth_log.txt` → it
should trigger `Suspicious_SSH_Bruteforce_Log_Pattern` → check the
Dashboard for the new alert → click in to triage it.
🧩 Detection rules included
Rule	Category	Severity
`Suspicious_PHP_Webshell_Indicators`	webshell	high
`Suspicious_Powershell_Obfuscation`	recon	medium
`Generic_Ransomware_Note_Indicators`	ransomware	critical
`Suspicious_SSH_Bruteforce_Log_Pattern`	recon	low
🛠️ Extending it
Add rules to `rules/*.yar` for patterns from your course/cert material
(LOLBins command lines, CVE exploitation strings, C2 user-agent strings)
Wire `watchdog` to auto-scan a log directory (`source='log_watch'` is
already stubbed into the schema for this)
Add a false-positive rate tracker by replaying known-benign samples
📚 Why this project
Writing/tuning YARA rules is directly relevant to GREM, GCFA, and
blue-team-adjacent OSCP material
The alert lifecycle (`new → triaged → confirmed/false_positive`)
mirrors real SIEM/SOAR triage workflows
Static-analysis-only design means it can be safely demoed with real
public indicator strings without running anything malicious
