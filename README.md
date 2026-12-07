# SaifEddine Belarbi

**Senior SOC Analyst & Team Lead** · SIEM · Detection Engineering · SOAR · Incident Response  
Tunisia · [saifbelaarbi.github.io](https://saifbelaarbi.github.io) · [LinkedIn](https://linkedin.com/in/belarbisaif) · [Email](mailto:saifeddinne.belaarbi@outlook.com)

I build and run security operations. I lead a SOC analyst team at **Ooredoo Tunisia**, a national telecom operator, where I onboard log sources, write correlation rules and automate triage with SOAR. Before that I spent 4+ years at **SAMA Partners**, a German-headquartered managed security services provider, where I co-founded the Tunis SOC and led it at 5–7 analysts.

Outside work I build detection-as-code and AI agents for the SOC.

### What I work on

- **Detection engineering:** correlation rules, log parsing and tuning across LogRhythm, IBM QRadar, Wazuh and Elastic Stack (300+ custom rules shipped to production)
- **SOAR and automation:** FortiSOAR, Shuffle, IBM Resilient and n8n playbooks for enrichment, triage and response
- **Incident response:** 50+ investigations end to end, 5+ of them critical, backed by a 50+ playbook IR library
- **Offensive security:** 20+ penetration tests across Active Directory, web applications and WAF-protected targets
- **AI for the SOC:** local LLMs, RAG over playbooks, and analyst agents wired into real SIEM and case-management tools

### Open-source projects

**[EVTX-Wazuh-rules](https://github.com/saifbelaarbi/EVTX-Wazuh-rules)** · Python  
Builds a MITRE ATT&CK-mapped Wazuh ruleset from Windows EVTX attack samples and SigmaHQ: 3,260 rules covering 288 techniques and all 12 tactics, validated by offline simulation and by CI against a live Wazuh manager. Two Claude agents onboard any new log source, one writing the decoder and one the rules.  
[Live coverage dashboard](https://saifbelaarbi.github.io/EVTX-Wazuh-rules/)

**[SOC Co-Pilot](https://github.com/saifbelaarbi/soc-co-pilot.01beta)** · Python, FastAPI  
An LLM agent that triages Wazuh alerts end to end. It queries Wazuh and DFIR-IRIS, pulls the matching playbook through RAG, builds an evidence chain and posts the summary to Teams or Discord. Write actions wait for analyst confirmation and every step is audit-logged. Runs on Ollama, Claude or GPT.

### Toolbox

**SIEM and detection:** LogRhythm, IBM QRadar, Wazuh, Elastic Stack, Splunk, Suricata, Sysmon, Sigma  
**SOAR, DFIR and threat intel:** FortiSOAR, Shuffle, IBM Resilient, n8n, DFIR-IRIS, TheHive, MISP, IntelOwl  
**Offensive and vulnerability management:** Burp Suite, Nmap, Nuclei, SQLMap, Nessus, OpenVAS  
**Network and identity:** FortiGate, Palo Alto, F5 BIG-IP, Microsoft Entra ID, Microsoft 365  
**Code:** Python, PowerShell, Bash, SQL  
**Frameworks:** MITRE ATT&CK, NIST CSF, ISO/IEC 27001

### Credentials

Cisco Certified CyberOps Associate · IBM Resilient SOAR Foundations  
National Engineering Diploma in Telecommunications, Cyber Security & Defense, SUP'COM (2022)
