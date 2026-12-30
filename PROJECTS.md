# Project catalog

This catalog groups the work in this repository by the engineering skill it demonstrates. Projects are intentionally small enough to review, run, and discuss in an interview.

## Security

| Project | What it demonstrates | Stack |
| --- | --- | --- |
| [authlog-sentinel](https://github.com/Zirphaz/authlog-sentinel) | Detection of brute force, password spraying, and credential stuffing in Linux and Windows logon events, mapped to MITRE ATT&CK | Python, pytest, GitHub Actions |
| [config-sentinel](https://github.com/Zirphaz/config-sentinel) | Checks for insecure settings in OpenSSH, Docker, Compose, and GitHub Actions files, with CWE mapping and SARIF output | Python, PyYAML, pytest, GitHub Actions |

## Main case study

| Project | Engineering focus | Stack |
| --- | --- | --- |
| [ZirphasOS](https://github.com/Zirphaz/zirphas-os) | Transactional repair-order workflow, RBAC, login throttling, security logs, versioned estimates, inventory, payments, and PostgreSQL concurrency | Python, FastAPI, PostgreSQL, SQLAlchemy, Alembic, Docker |

## Applications and integrations

| Project | What it demonstrates | Stack |
| --- | --- | --- |
| [Business dashboard](projects/web-dashboard/README.md) | Responsive data presentation, derived metrics, stock alerts, and a production build | React, JavaScript, Vite, CSS |
| [Discord support bot](projects/discord-support-bot/README.md) | Ticket workflow, permissions, private channels, logs, and Discord API integration | Node.js, Discord.js, Docker |
| [Market automation](projects/market-automation/README.md) | Products, inventory, sales, category reports, persistence, and tests in a CLI | Python, SQLite, unittest |
| [Rental website](projects/residencial-matilde-carreiro-site/README.md) | A responsive site for a real local use case, including property filters and a WhatsApp inquiry flow | HTML, CSS, JavaScript |

## Engineering exercises

| Project | What it demonstrates | Stack |
| --- | --- | --- |
| [Interactive movement systems](projects/ue5-movement-system/README.md) | Movement logic and interaction prototypes for Unreal Engine and Unity | Unreal Engine 5, Unity, C++, Lua |
| [Apartment management concept](projects/apartment-management/README.md) | Domain organization for property records, maintenance, and operational queries | Python, SQL, JSON |
| [Portfolio website](projects/professional-portfolio/README.md) | Static publishing, responsive presentation, and project navigation | HTML, CSS, GitHub Pages |

The applications aimed at Brazilian users keep their product interface in Brazilian Portuguese. Their engineering documentation is written in English.
