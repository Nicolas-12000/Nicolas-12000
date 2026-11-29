<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
  <img src="assets/header-light.svg" width="100%" alt="Nicolás García Pasmiño. Software Engineer, backend, cloud and security. I build backend systems, the cloud they run on and the security around them.">
</picture>

<p>
  <a href="https://nicolas-garcia-pasmino.vercel.app"><b>Portfolio</b></a> &nbsp;·&nbsp;
  <a href="https://www.linkedin.com/in/nicolas-garcia-pasmino">LinkedIn</a> &nbsp;·&nbsp;
  <a href="mailto:nicolas.garcia.pasmino@gmail.com">nicolas.garcia.pasmino@gmail.com</a>
</p>

I work on the backend, the infrastructure under it and the security around it, mostly where a wrong answer costs something real: health records, money and who gets to see what. I write down why a system is built the way it is, and I'm just as clear about what it doesn't do.

### Now

- Sole developer of the IV-mixture software at a hospital compounding pharmacy (client code, private).
- Finishing my software engineering degree at Universidad Cooperativa de Colombia through a diploma in software architecture.
- Going deeper into cloud architecture and DevSecOps.
- Open to backend and cloud roles, remote.

<sub>Updated November 2026</sub>

### Selected work

<p align="center">
<a href="https://github.com/Nicolas-12000/Nitida"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/card-nitida-dark.svg"><img src="assets/card-nitida-light.svg" width="48%" alt="Nítida. Multi-tenant SaaS with a chained, signed service history where any tampering is detected."></picture></a>&nbsp;<a href="https://github.com/Nicolas-12000/Pilo"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/card-pilo-dark.svg"><img src="assets/card-pilo-light.svg" width="48%" alt="PILO. AI extracts the paperwork and suggests; deterministic server rules decide the case."></picture></a>
</p>
<p align="center">
<a href="https://github.com/Jonar519/DSCOPS"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/card-dscops-dark.svg"><img src="assets/card-dscops-light.svg" width="48%" alt="DSCOPS. A compiler that checks infrastructure against 10 security rules before generating it."></picture></a>&nbsp;<a href="https://pitaya-nine.vercel.app"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/card-pitaya-dark.svg"><img src="assets/card-pitaya-light.svg" width="48%" alt="PITAYA. Which Facebook Ads campaigns convert, and how to split the next budget. Live demo."></picture></a>
</p>
<p align="center">
<a href="https://github.com/Nicolas-12000/RedSalud-Andina"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/card-redsalud-andina-dark.svg"><img src="assets/card-redsalud-andina-light.svg" width="48%" alt="RedSalud Andina. A rural health network that keeps working offline, with audited reads."></picture></a>&nbsp;<a href="https://github.com/Nicolas-12000/ECOS"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/card-ecos-dark.svg"><img src="assets/card-ecos-light.svg" width="48%" alt="ECOS. Early warning for vector-borne diseases, two to four weeks ahead."></picture></a>
</p>

### Where to look first

If you have five minutes, these files say more than any list of skills:

| Project | Open this | What it shows |
|---|---|---|
| **Nítida** | [Threat model](https://github.com/Nicolas-12000/Nitida/blob/main/docs/amenazas.md) · [OWASP map](https://github.com/Nicolas-12000/Nitida/blob/main/docs/owasp-top10.md) · [ADRs](https://github.com/Nicolas-12000/Nitida/tree/main/docs/decisiones) | STRIDE, and each OWASP Top 10:2025 risk mapped to a control, a test and a file. Row-Level Security per tenant. |
| **DSCOPS** | [Security rules](https://github.com/Jonar519/DSCOPS/blob/main/docs/rules.md) · [Architecture](https://github.com/Jonar519/DSCOPS/blob/main/docs/architecture.md) | LALR grammar → IR → four generators. Rules exit non-zero, so it works as a CI gate. |
| **RedSalud Andina** | [Audit report](https://github.com/Nicolas-12000/RedSalud-Andina/blob/main/docs/audit/who-read-report.json) · [ADRs](https://github.com/Nicolas-12000/RedSalud-Andina#adrs) | Who read a record and why, as a deterministic report verified by a test. A modular monolith checked by ArchUnit. |
| **Zignum** | [KMS deny evidence](https://github.com/Nicolas-12000/Zignum/blob/main/docs/images/Access-Denied.png) · [Repo](https://github.com/Nicolas-12000/Zignum) | A key policy that denies everyone except one Lambda, proven by a direct S3 download failing at KMS. |
| **PITAYA** | [Live demo](https://pitaya-nine.vercel.app) · [API status](https://pitaya-nine.vercel.app/status) · [CRISP-DM](https://github.com/Nicolas-12000/PITAYA/tree/main/docs/crisp-dm) | A deployed model with a documented API, and the same quality bar (ruff, mypy, pytest) locally and in CI. |

### How I work

- **Decisions are written down.** 16 ADRs in Nítida, 7 in RedSalud Andina, 3 in [Rapidos](https://github.com/Nicolas-12000/Rapidos), including what I chose *not* to split.
- **Security runs in the pipeline, not after it.** gitleaks, Trivy, CodeQL, SonarQube, ZAP, mutation tests and an SBOM in Nítida's CI.
- **AI suggests, deterministic code decides.** In PILO the server rules own the case state; in [Volty](https://github.com/Nicolas-12000/Volty) a linear optimizer owns the schedule.
- **Limits are documented, not hidden.** Each project says what it doesn't do yet, and why.

### Stack

**Backend** &nbsp; Java · Spring Boot · Python · FastAPI · Node.js<br>
**Cloud & ops** &nbsp; AWS · Docker · Terraform · GitHub Actions · Linux<br>
**Data** &nbsp; PostgreSQL · MySQL · Kafka · RabbitMQ · Spark<br>
**Frontend** &nbsp; Next.js · React · TypeScript · Tailwind<br>
**Practice** &nbsp; Modular monoliths · ADRs · Testing · OWASP

---

<sub>Español nativo · English C1 · Full case studies on my <a href="https://nicolas-garcia-pasmino.vercel.app">portfolio</a></sub>
