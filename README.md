<p>
<picture>
  <source media="(max-width: 600px)" srcset="assets/hero-mobile.svg">
  <img src="assets/hero.svg" width="100%" alt="Muhammad Hussain Zahid, DevOps Engineer at MadsGency. Kubernetes, zero-downtime delivery, AWS and Azure.">
</picture>
</p>

I'm a DevOps engineer in Karachi, Pakistan. I run production APIs on Kubernetes, build the pipelines that ship them, and watch them in Grafana. At MadsGency I moved the EMS backend from Docker Swarm to k3s, and I'm now rebuilding Plug Agent on a two-node cluster.

<p>
  <a href="https://hussain-puce.vercel.app/"><img src="assets/btn-portfolio.svg" height="40" alt="Portfolio"></a>
  <a href="https://www.linkedin.com/in/muhammad-hussain-zahid-25581a3ab"><img src="assets/btn-linkedin.svg" height="40" alt="LinkedIn"></a>
  <a href="mailto:muhammadhussainzahid2005@gmail.com"><img src="assets/btn-email.svg" height="40" alt="Email me"></a>
</p>

<p>
<picture>
  <source media="(max-width: 600px)" srcset="assets/metrics-mobile.svg">
  <img src="assets/metrics.svg" width="100%" alt="0 of 877 health checks failed during a live rollout. 3 to 6 autoscaled API pods. 12 Slack alerts on the production cluster. 12,608 Prowler checks run on AWS and Azure.">
</picture>
</p>

## A request through my cluster

<p>
<picture>
  <source media="(max-width: 600px)" srcset="assets/request-path-mobile.svg">
  <img src="assets/request-path.svg" width="100%" alt="Animated diagram: requests go from the internet through a Cloudflare Tunnel to Traefik, then to 3 to 6 autoscaled FastAPI pods, which use Redis. Grafana monitors everything.">
</picture>
</p>

This is the EMS backend I run at MadsGency.

- **Deploys don't drop traffic.** I fired a health check every half second through a live rolling update: 877 checks, 0 failed.
- **Bad releases undo themselves.** GitHub Actions tests the code, pushes the image to GHCR and deploys it. If the rollout fails, the script rolls back on its own.
- **Nothing is open that doesn't need to be.** Only Traefik can reach the API, and only the API can reach Redis.
- **Outages get written up.** I traced one 9-minute outage to database calls that had no timeout.

<details>
<summary><b>See the Grafana dashboard</b></summary>
<br>
<img src="assets/grafana-cluster.png" width="100%" alt="Grafana overview of the EMS cluster: 1 node ready, 16 pods running, no restarts, no OOM-killed pods, with CPU, memory, disk and network graphs.">
</details>

## Projects

<p>
<a href="https://github.com/muhammad-hussian-zahid/security-platform"><picture>
  <source media="(max-width: 600px)" srcset="assets/project-security-mobile.svg">
  <img src="assets/project-security.svg" width="100%" alt="Security Platform: scans feed an OPA and Sentinel gate that stops insecure deployments">
</picture></a>
</p>

**[Security Platform](https://github.com/muhammad-hussian-zahid/security-platform)** scans AWS and Azure, scores each risk in dollars and blocks insecure deployments before they ship. The policy gates stopped 7 of them, and my IAM scripts found 2 privilege-escalation chains, both now fixed.

`Prowler` `ScoutSuite` `Cloud Custodian` `OPA` `Sentinel` `Terraform` `Python`

<br>

<p>
<a href="https://github.com/muhammad-hussian-zahid/Wanderlust-DevOps-Portfolio"><picture>
  <source media="(max-width: 600px)" srcset="assets/project-wanderlust-mobile.svg">
  <img src="assets/project-wanderlust.svg" width="100%" alt="Wanderlust pipeline: Jenkins, Trivy, SonarQube, Docker, Argo CD, Kubernetes">
</picture></a>
</p>

**[Wanderlust](https://github.com/muhammad-hussian-zahid/Wanderlust-DevOps-Portfolio)** is a full DevSecOps pipeline for a MERN app that runs inside one GitHub Codespace, with no cloud account. Jenkins scans, builds and pushes the images, then Argo CD syncs them to Kubernetes. Adapted from the open-source [Wanderlust Mega Project](https://github.com/DevMadhup/Wanderlust-Mega-Project) by DevMadhup.

`Jenkins` `Trivy` `OWASP Dependency-Check` `SonarQube` `Argo CD` `kind` `Prometheus`

<br>

<p>
<a href="https://github.com/muhammad-hussian-zahid/careslot"><picture>
  <source media="(max-width: 600px)" srcset="assets/project-careslot-mobile.svg">
  <img src="assets/project-careslot.svg" width="100%" alt="CareSlot: Next.js, FastAPI and PostgreSQL, with pytest, lint, type-check and build in CI">
</picture></a>
</p>

**[CareSlot](https://github.com/muhammad-hussian-zahid/careslot)** is a clinic booking system for patients, doctors and admins. It protects against double booking, keeps login tokens out of the browser's JavaScript, and runs its tests on every push.

`Next.js` `FastAPI` `PostgreSQL` `Alembic` `Docker Compose` `GitHub Actions`

## Tools I work with

<p>
<picture>
  <source media="(max-width: 600px)" srcset="assets/stack-mobile.svg">
  <img src="assets/stack.svg" width="100%" alt="Docker, Kubernetes, k3s, Helm, GitHub Actions, Jenkins, Argo CD, Git, AWS, Azure, Cloudflare, Traefik, Terraform, Ansible, Trivy, SonarQube, Prometheus, Grafana, PostgreSQL, Redis, RHEL, Ubuntu, Bash, Python">
</picture>
</p>

## Background

| Role or qualification | When |
|---|---|
| **DevOps Engineer**, MadsGency | Nov 2026 to present |
| **Cloud & DevOps Intern**, Al Nafi Cloud ([letter](https://hussain-puce.vercel.app/docs/alnafi-internship-letter.pdf)) | Jan 2025 to Jan 2026 |
| **Diploma in AI Operations**, EduQual RQF Level 6, 90% | Aug 2024 to Jul 2026 |
| **Intermediate in Computer Science**, 87.55%, 7th position in the board | Jul 2022 to Jul 2024 |

Want to talk about Kubernetes, pipelines or cloud work? Email me at [muhammadhussainzahid2005@gmail.com](mailto:muhammadhussainzahid2005@gmail.com).
