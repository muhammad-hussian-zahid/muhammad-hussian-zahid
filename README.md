<p>
<picture>
  <source media="(max-width: 600px)" srcset="assets/hero-mobile.svg">
  <img src="assets/hero.svg" width="100%" alt="Muhammad Hussain Zahid, DevOps Engineer at MadsGency. Illustration: a crane loads tool containers onto a ship at sunset.">
</picture>
</p>

<p align="center">
  <a href="https://hussain-puce.vercel.app/"><img src="assets/btn-portfolio.svg" height="44" alt="Portfolio"></a>
  <a href="https://www.linkedin.com/in/muhammad-hussain-zahid-25581a3ab"><img src="assets/btn-linkedin.svg" height="44" alt="LinkedIn"></a>
  <a href="mailto:muhammadhussainzahid2005@gmail.com"><img src="assets/btn-email.svg" height="44" alt="Email me"></a>
</p>

I'm a DevOps engineer in Karachi, Pakistan. I run production APIs on Kubernetes, build the pipelines that ship them, and get the Slack alert when something breaks.

<p>
<picture>
  <source media="(max-width: 600px)" srcset="assets/terminal-mobile.svg">
  <img src="assets/terminal.svg" width="100%" alt="A terminal prints about.yaml: DevOps engineer at MadsGency, working with AWS, Azure, Kubernetes, k3s, Docker, GitHub Actions, Jenkins, Argo CD, Prometheus and Grafana. Beside it, a rolling update replaces three pods: 877 health checks sent, 0 failed.">
</picture>
</p>

## ⚓ In production

- **EMS backend on k3s.** I moved it off Docker Swarm. It scales from 3 to 6 pods on CPU and sits behind a Cloudflare Tunnel, so the server has no public IP.
- **Deploys nobody notices.** I sent 877 health checks through a live rolling update and none failed. If a rollout does break, the deploy script rolls it back.
- **Alerts before complaints.** Grafana Cloud watches the cluster and 12 alerts go to Slack. I traced one 9-minute outage to database calls that had no timeout.
- **Plug Agent, in progress.** I'm rebuilding it on a two-node k3s cluster, with its dashboards and alert rules kept in git.

<details>
<summary><b>Open the Grafana dashboard</b></summary>
<br>
<img src="assets/grafana-cluster.png" width="100%" alt="Grafana overview of the EMS cluster: 1 node ready, 16 pods running, no restarts, no OOM-killed pods, with CPU, memory, disk and network graphs.">
</details>

## 🔁 How I ship

<p>
<picture>
  <source media="(max-width: 600px)" srcset="assets/loop-mobile.svg">
  <img src="assets/loop.svg" width="100%" alt="DevOps loop: code with Git, provision with Terraform, build with Docker, scan with Trivy, release with GitHub Actions, deploy with Argo CD, run on Kubernetes, watch in Grafana.">
</picture>
</p>

## 📦 Projects

<p>
<a href="https://github.com/muhammad-hussian-zahid/security-platform"><picture>
  <source media="(max-width: 600px)" srcset="assets/project-security-mobile.svg">
  <img src="assets/project-security.svg" width="100%" alt="Security Platform: multi-cloud governance on AWS and Azure">
</picture></a>
</p>

Scans AWS and Azure, puts a dollar value on each risk and blocks insecure deployments before they ship. It ran 12,608 Prowler checks, its policy gates stopped 7 deployments, and my IAM scripts found 2 privilege-escalation chains, both now fixed. **[See the code](https://github.com/muhammad-hussian-zahid/security-platform)**

<p>
<a href="https://github.com/muhammad-hussian-zahid/Wanderlust-DevOps-Portfolio"><picture>
  <source media="(max-width: 600px)" srcset="assets/project-wanderlust-mobile.svg">
  <img src="assets/project-wanderlust.svg" width="100%" alt="Wanderlust: DevSecOps and GitOps pipeline">
</picture></a>
</p>

A full DevSecOps pipeline for a MERN app that runs inside one GitHub Codespace, with no cloud account. Jenkins scans, builds and pushes the images, then Argo CD syncs them to Kubernetes. Adapted from the open-source [Wanderlust Mega Project](https://github.com/DevMadhup/Wanderlust-Mega-Project) by DevMadhup. **[See the code](https://github.com/muhammad-hussian-zahid/Wanderlust-DevOps-Portfolio)**

<p>
<a href="https://github.com/muhammad-hussian-zahid/careslot"><picture>
  <source media="(max-width: 600px)" srcset="assets/project-careslot-mobile.svg">
  <img src="assets/project-careslot.svg" width="100%" alt="CareSlot: clinic booking, tested on every push">
</picture></a>
</p>

Clinic booking for patients, doctors and admins, built with Next.js and FastAPI. It protects against double booking and keeps login tokens out of the browser's JavaScript. **[See the code](https://github.com/muhammad-hussian-zahid/careslot)**

## 🏗️ The container yard

<p>
<picture>
  <source media="(max-width: 600px)" srcset="assets/tools-mobile.svg">
  <img src="assets/tools.svg" width="100%" alt="Docker, Kubernetes, k3s, Helm, GitHub Actions, Jenkins, Argo CD, Git, AWS, Azure, Cloudflare, Traefik, Terraform, Ansible, Trivy, SonarQube, Prometheus, Grafana, PostgreSQL, Redis, RHEL, Ubuntu, Bash, Python">
</picture>
</p>

## 🧭 Logbook

| Role or qualification | When |
|---|---|
| **DevOps Engineer**, MadsGency | Nov 2026 to present |
| **Cloud & DevOps Intern**, Al Nafi Cloud ([letter](https://hussain-puce.vercel.app/docs/alnafi-internship-letter.pdf)) | Jan 2025 to Jan 2026 |
| **Diploma in AI Operations**, EduQual RQF Level 6, 90% | Aug 2024 to Jul 2026 |
| **Intermediate in Computer Science**, 87.55%, 7th position in the board | Jul 2022 to Jul 2024 |

<p>
<img src="assets/footer.svg" width="100%" alt="A small container ship sails across the sea at sunset">
</p>
