<h1 align="center">Hi, I'm Haroun 👋</h1>
<p align="center">
  Software engineering student at <b>INSAT</b> (Tunisia) · Focused on <b>DevOps</b>, CI/CD and making deployments safe to ship and safe to roll back.
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/harounmehdaoui/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="mailto:mehdaoui.haroun.edu@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=flat&logo=gmail&logoColor=white" alt="Email"></a>
</p>

---

### 🔭 What I'm working on

**[RigSeal / Rollback Gate](https://github.com/Hron-5/rigseal)** — a GitHub Action that answers one question on every pull request: *if this ships and we have to roll back, will the previous release still work against the database?*
It reads Prisma migrations, compares them to the base schema, and labels each change **SAFE**, **RISKY** or **UNSAFE** with the reason and a suggested fix, posted as a PR comment. Reports can be signed with cosign.
→ See it in action in **[rollback-gate-demo](https://github.com/Hron-5/rollback-gate-demo)**: PR #1 breaks rollback to v1, PR #2 shows the safe way to make the same change.

### 🌍 Open source contributions

| Project | Contribution | Status |
|---|---|---|
| [**k8up-io/k8up**](https://github.com/k8up-io/k8up) | [Publish the Helm chart to an OCI registry (ghcr.io) and sign it with Cosign](https://github.com/k8up-io/k8up/pull/1308): keyless signing by digest, verification in the same release job, and docs for installing and verifying | ![Merged](https://img.shields.io/badge/merged-8957e5?style=flat&logo=githubactions&logoColor=white) |
| [**kubermatic/kubeone**](https://github.com/kubermatic/kubeone) | [Fix permissions of hidden files in `/etc/cni/net.d`](https://github.com/kubermatic/kubeone/pull/4350): the permission fixer skipped dotfiles, which made CIS control 1.1.9 fail on control-plane nodes | ![Merged](https://img.shields.io/badge/merged-8957e5?style=flat&logo=kubernetes&logoColor=white) |
| [**kubermatic/docs**](https://github.com/kubermatic/docs) | [CIS benchmark results for KubeOne 1.15 with Kubernetes 1.37](https://github.com/kubermatic/docs/pull/2378): ran the Trivy CIS scan on AWS and documented every control's result | ![Open](https://img.shields.io/badge/in_review-238636?style=flat&logo=github&logoColor=white) |
| [**aquasecurity/trivy-checks**](https://github.com/aquasecurity/trivy-checks) | [Check CNI files instead of directories in CIS 1.1.9 / 1.1.10](https://github.com/aquasecurity/trivy-checks/pull/695): the node-collector `stat`ed the `/etc/cni/net.d` directory, so 1.1.9 failed on every control-plane node and loose CNI file permissions went undetected ([reported here](https://github.com/aquasecurity/trivy/discussions/11863)) | ![Open](https://img.shields.io/badge/in_review-238636?style=flat&logo=github&logoColor=white) |

### 🛠️ Featured projects

| Project | What it is | Stack |
|---|---|---|
| [**rigseal**](https://github.com/Hron-5/rigseal) | Rollback-safety checks for Prisma migrations in CI | GitHub Actions · TypeScript · Prisma · PostgreSQL · cosign |
| [**rollback-gate-demo**](https://github.com/Hron-5/rollback-gate-demo) | Live demo repo with a breaking PR and a safe PR | Docker Compose · GitHub Actions |
| [**Rust-Shell**](https://github.com/Hron-5/Rust-Shell) | A small Unix-style shell written to learn Rust and how shells work (includes a very important `floppa` command 🐱) | Rust |
| [**Formation_HTML_CSS_JS**](https://github.com/Hron-5/Formation_HTML_CSS_JS) | Interactive 7-step beginner workshop for HTML, CSS & JS with in-browser labs | HTML · CSS · JavaScript |

### 🔐 DevSecOps pipeline — StartNow

A self-hosted push-to-production pipeline where nothing ships until it passes three security gates:

- **Gated CI:** a Jenkins declarative pipeline runs **Gitleaks** (secrets), **OWASP Dependency-Check** (CVEs vs. NVD) and **SonarQube** (SAST / code quality) on every push. SBOMs and findings flow into **Dependency-Track**.
- **Build & deploy:** multi-stage, non-root **Docker** images are pushed to a registry, then deployed to a VPS over **SSH** with **Docker Compose**.
- **Observability:** **Prometheus** scrapes the app's `/metrics`, **Grafana** dashboards the data, and **Alertmanager** routes alerts to the on-call team.

### ⚙️ DevOps toolbox

**CI/CD & containers**
![Jenkins](https://img.shields.io/badge/Jenkins-D24939?style=for-the-badge&logo=jenkins&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Docker Compose](https://img.shields.io/badge/Docker_Compose-1D63ED?style=for-the-badge&logo=docker&logoColor=white)

**Security (DevSecOps)**
![SonarQube](https://img.shields.io/badge/SonarQube-4E9BCD?style=for-the-badge&logo=sonarqubeserver&logoColor=white)
![Gitleaks](https://img.shields.io/badge/Gitleaks-8B1E3F?style=for-the-badge&logo=git&logoColor=white)
![OWASP Dependency-Check](https://img.shields.io/badge/OWASP_Dependency--Check-000000?style=for-the-badge&logo=owasp&logoColor=white)
![Dependency-Track](https://img.shields.io/badge/Dependency--Track-4B5BD7?style=for-the-badge&logo=owasp&logoColor=white)
![cosign](https://img.shields.io/badge/cosign-2E2E2E?style=for-the-badge&logo=sigstore&logoColor=white)

**Monitoring**
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=for-the-badge&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=for-the-badge&logo=grafana&logoColor=white)
![Alertmanager](https://img.shields.io/badge/Alertmanager-E6522C?style=for-the-badge&logo=prometheus&logoColor=white)

**Cloud & infrastructure**
![AWS](https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazonwebservices&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=for-the-badge&logo=gnubash&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=for-the-badge&logo=prisma&logoColor=white)

<sub>Languages: TypeScript · Python · Rust · JavaScript</sub>

### 🌱 Currently

- Taking Rollback Gate from static checks toward rollback rehearsals and attestations
- Open to DevOps / platform engineering internships

<p align="center"><img src="https://github-readme-stats.vercel.app/api?username=Hron-5&show_icons=true&hide_border=true&theme=transparent" alt="GitHub stats" height="150"></p>
