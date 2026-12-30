# Samuel Ferreira

I am a Systems Analysis and Development student in Brazil, specializing in **defensive security**: detecting attacks in logs, finding insecure configurations, and building back-end services that are hard to misuse.

I come to security from back-end development in Python, so my projects cover both sides: tools that find problems, and an application where the controls are implemented and tested.

[Portfolio](https://zirphaz.github.io/Zirphaz/) · [LinkedIn](https://www.linkedin.com/in/samuelferreira-dev/) · [Project catalog](PROJECTS.md) · [English resume](Samuel_Ferreira_Resume_2026.pdf)

## Security projects

### [authlog-sentinel — attack detection in authentication logs](https://github.com/Zirphaz/authlog-sentinel)

A Python command line tool with no dependencies that reads Linux and Windows logon events and reports credential attacks.

- Detects brute force, password spraying, distributed attacks on one account, and logins that succeed after repeated failures
- Maps each finding to MITRE ATT&CK T1110 and suggests the next step
- Writes an HTML report, and treats log content as hostile input
- Reads the JSON security events written by ZirphasOS, so the application and the detector work together

### [config-sentinel — insecure configuration scanner](https://github.com/Zirphaz/config-sentinel)

A Python command line tool that checks `sshd_config`, Dockerfiles, Docker Compose files, and GitHub Actions workflows.

- 23 rules with severity, CWE, exact line, and suggested fix
- Text, JSON, and SARIF output, and a GitHub Action that can gate a pipeline
- Never prints the secrets it finds

### [ZirphasOS — an application with security controls](https://github.com/Zirphaz/zirphas-os)

A FastAPI and PostgreSQL repair shop system that shows secure development in a complete product.

- Argon2 password hashing, short-lived tokens with revocation, and role-based access
- Login throttling and structured security logs
- Uploaded photos are validated and re-encoded, and customer tracking links are stored as hashes
- Static analysis (ruff, bandit) and dependency auditing (pip-audit) in CI
- Automated tests, including PostgreSQL concurrency cases

Other work, including front-end projects, integrations, and automation, is in the [project catalog](PROJECTS.md).

## Technical focus

| Area | Tools and practices |
| --- | --- |
| Detection | Log parsing, time-window rules, MITRE ATT&CK mapping |
| Hardening | OpenSSH, Docker, Docker Compose, GitHub Actions, least privilege, CWE mapping |
| Application security | Argon2, JWT revocation, RBAC, rate limiting, input validation, security headers |
| Secure delivery | GitHub Actions, ruff, bandit, pip-audit, Dependabot, SARIF |
| Back end | Python, FastAPI, Go, Node.js, REST APIs |
| Data | PostgreSQL, SQLAlchemy, SQLite, migrations, transactions |
| Front end | React, JavaScript, TypeScript, HTML, CSS |

## What I am studying

I am completing a degree in **Systems Analysis and Development** and studying networks, operating systems, log analysis, and secure software development. Each project documents its limitations, because knowing what a tool misses matters as much as knowing what it finds.

## Contact

The best way to reach me about internships and junior roles in security or back-end development is through [LinkedIn](https://www.linkedin.com/in/samuelferreira-dev/).
