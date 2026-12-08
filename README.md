## Hi, I'm Tadiwa 👋

Backend developer and cybersecurity graduate (B.S. Cybersecurity, 2026) focused on cloud security, secure software development, and infrastructure automation. **Open to Cloud Security, DevSecOps, and SOC roles.**

I build RESTful APIs, database-driven applications, containerized services, and cloud security pipelines that detect, prevent, and respond to threats. I'm interested in cloud security engineering, infrastructure as code, and AI.

## Technical Focus

**Cloud & Security**
- AWS (EC2, RDS, S3, IAM, CloudTrail, GuardDuty, EventBridge, Lambda)
- Terraform (Infrastructure as Code)
- Checkov (static analysis), Trivy (container image scanning), and GitHub Actions (CI)
- IAM policy design, threat detection, MITRE ATT&CK

**Backend & Languages**
- Java, Python (boto3, Slack Bolt), SQL, Bash, C++, Linux
- Spring Boot, Django, Flask, HTML, 
- RESTful APIs, OpenAPI/Swagger, automated testing
- PostgreSQL, MySQL, Redis

**Tools & Systems**
- Docker, Docker Compose
- Git, GitHub, Linux (RHEL 8/9)
- Networking fundamentals (Cisco CCNA: Introduction to Networks)
- Authentication, MFA, secure application design

## Featured Projects

**[Cloud SIEM Detection Lab](https://github.com/tadiwah-alt/cloud-siem-detection-lab)**
A detect, prevent, respond pipeline built entirely in Terraform on AWS. CloudTrail logs to S3, and GuardDuty findings are documented against MITRE ATT&CK. An EventBridge rule triggers a Lambda function that disables compromised IAM access keys. Checkov scans every push through GitHub Actions, and each accepted risk is documented. The repo includes a debugging write-up.
*Stack: Terraform, AWS, Python, GitHub Actions*

**[Container Scanning Pipeline](https://github.com/tadiwah-alt/container-scanning-pipeline)**
A GitHub Actions pipeline that builds a Flask API image and scans it with Trivy, failing the build on fixable HIGH and CRITICAL findings. The baseline had 2 fixable findings (vulnerable copies bundled inside `setuptools`) and 44 OS findings with no patch available. I fixed the fixable ones, pinned the base image and every dependency, added a `.dockerignore`, and ran the container as a non-root user. When a newer vulnerability database later surfaced 4 more fixable OS findings with no code change, `apt-get upgrade` cleared them. The 47 findings that still have no patch (11 unique CVEs) are documented as accepted risks, and the Trivy action is pinned to a commit SHA.
*Stack: Docker, Trivy, GitHub Actions*

**[Cybersecurity RAG Education System](https://github.com/tadiwah-alt/cybersecurity-rag-capstone)**
Team capstone: a Python retrieval-augmented generation system using ChromaDB and OpenAI APIs, with custom retrieval evaluation metrics and a Streamlit dashboard. I served as Lead AI & Application Security Developer.
*Stack: Python, ChromaDB, OpenAI API, Streamlit*

**[Dockerized Banking Application](https://github.com/tadiwah-alt/cloud-banking-api)**
Flask and PostgreSQL application containerized with Docker Compose, with environment-based configuration and deployment documentation.
*Stack: Flask, PostgreSQL, Docker Compose*

**[PL FootSmart](https://github.com/tadiwah-alt/pl-it-bot)**
A Slack bot that explains IT concepts through Premier League analogies. It has a no-repeat fact command and an interactive quiz with answer checking and input validation. Built with Python, Slack Bolt, and Socket Mode, with secrets kept out of source control.
*Stack: Python, Slack Bolt*

## Currently Learning

- AWS Solutions Architect Associate (exam scheduled)
- Data structures and algorithms in Python
- Container and supply chain security
- AI agents and Machine Learning
- AI-assisted security tooling and LLM security
