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

<h3>
<picture>
  <source media="(max-width: 600px)" srcset="assets/head-production-mobile.svg">
  <img src="assets/head-production.svg" width="100%" alt="In production">
</picture>
</h3>

<p>
<picture>
  <source media="(max-width: 600px)" srcset="assets/autoscale-mobile.svg">
  <img src="assets/autoscale.svg" width="100%" alt="Illustration of autoscaling: CPU climbs past the 65 percent target, the cluster grows from 3 to 6 pods, a Slack alert fires, then it scales back down.">
</picture>
</p>

That's how the EMS backend at MadsGency handles a CPU spike. I moved it from Docker Swarm to k3s, behind a Cloudflare Tunnel, so the server has no public IP.

- **Deploys nobody notices.** I sent 877 health checks through a live rolling update and none failed. If a rollout breaks, the deploy script rolls it back.
- **Alerts before complaints.** 12 Grafana alerts go to Slack. I traced one 9-minute outage to database calls that had no timeout.
- **Next up: Plug Agent.** I'm rebuilding it on a two-node k3s cluster, with its dashboards and alert rules kept in git.

<details>
<summary><b>Open the real Grafana dashboard</b></summary>
<br>
<img src="assets/grafana-cluster.png" width="100%" alt="Grafana overview of the EMS cluster: 1 node ready, 16 pods running, no restarts, no OOM-killed pods, with CPU, memory, disk and network graphs.">
</details>

<h3>
<picture>
  <source media="(max-width: 600px)" srcset="assets/head-ship-mobile.svg">
  <img src="assets/head-ship.svg" width="100%" alt="How I ship">
</picture>
</h3>

<p>
<picture>
  <source media="(max-width: 600px)" srcset="assets/loop-mobile.svg">
  <img src="assets/loop.svg" width="100%" alt="DevOps loop: code with Git, provision with Terraform, build with Docker, scan with Trivy, release with GitHub Actions, deploy with Argo CD, run on Kubernetes, watch in Grafana.">
</picture>
</p>

<h3>
<picture>
  <source media="(max-width: 600px)" srcset="assets/head-projects-mobile.svg">
  <img src="assets/head-projects.svg" width="100%" alt="Projects">
</picture>
</h3>

<p>
<a href="https://github.com/muhammad-hussian-zahid/security-platform"><picture>
  <source media="(max-width: 600px)" srcset="assets/project-security-mobile.svg">
  <img src="assets/project-security.svg" width="100%" alt="Security Platform: finds cloud risk, prices it in dollars and blocks bad deploys. 12,608 checks run, 7 deploys blocked, 2 IAM chains fixed.">
</picture></a>
</p>

**[Security Platform](https://github.com/muhammad-hussian-zahid/security-platform)** scans AWS and Azure with Prowler, ScoutSuite and Cloud Custodian. OPA and Sentinel policies stop insecure deployments before they ship.

<p>
<a href="https://github.com/muhammad-hussian-zahid/Wanderlust-DevOps-Portfolio"><picture>
  <source media="(max-width: 600px)" srcset="assets/project-wanderlust-mobile.svg">
  <img src="assets/project-wanderlust.svg" width="100%" alt="Wanderlust: a full DevSecOps pipeline that needs no cloud account. Build, scan, quality, push, sync, run.">
</picture></a>
</p>

**[Wanderlust](https://github.com/muhammad-hussian-zahid/Wanderlust-DevOps-Portfolio)** runs a MERN app from commit to Kubernetes inside one GitHub Codespace. Adapted from the open-source [Wanderlust Mega Project](https://github.com/DevMadhup/Wanderlust-Mega-Project) by DevMadhup.

<p>
<a href="https://github.com/muhammad-hussian-zahid/careslot"><picture>
  <source media="(max-width: 600px)" srcset="assets/project-careslot-mobile.svg">
  <img src="assets/project-careslot.svg" width="100%" alt="CareSlot: clinic booking that refuses to double-book a doctor. Every push runs pytest, lint, type checks and a build.">
</picture></a>
</p>

**[CareSlot](https://github.com/muhammad-hussian-zahid/careslot)** serves patients, doctors and admins with Next.js and FastAPI, and keeps login tokens out of the browser's JavaScript.

<h3>
<picture>
  <source media="(max-width: 600px)" srcset="assets/head-tools-mobile.svg">
  <img src="assets/head-tools.svg" width="100%" alt="Toolbox">
</picture>
</h3>

<p>
<picture>
  <source media="(max-width: 600px)" srcset="assets/tools-mobile.svg">
  <img src="assets/tools.svg" width="100%" alt="Docker, Kubernetes, k3s, Helm, GitHub Actions, Jenkins, Argo CD, Git, AWS, Azure, Cloudflare, Traefik, Terraform, Ansible, Trivy, SonarQube, Prometheus, Grafana, PostgreSQL, Redis, RHEL, Ubuntu, Bash, Python">
</picture>
</p>

<h3>
<picture>
  <source media="(max-width: 600px)" srcset="assets/head-route-mobile.svg">
  <img src="assets/head-route.svg" width="100%" alt="The route so far">
</picture>
</h3>

<p>
<picture>
  <source media="(max-width: 600px)" srcset="assets/route-mobile.svg">
  <img src="assets/route.svg" width="100%" alt="Career route: Intermediate in Computer Science, 2022 to 2024, 87.55%, 7th in the board. Diploma in AI Operations, 2024 to 2026, EduQual Level 6, 90%. Cloud and DevOps Intern at Al Nafi Cloud, 2025 to 2026. DevOps Engineer at MadsGency, Nov 2026 to now.">
</picture>
</p>

<p align="center">
  Hiring, or stuck on a cluster? <a href="mailto:muhammadhussainzahid2005@gmail.com"><b>Send me an email</b></a> or read my <a href="https://hussain-puce.vercel.app/docs/alnafi-internship-letter.pdf">internship letter</a>.
</p>

<p>
<img src="assets/footer.svg" width="100%" alt="A small container ship sails across the sea at sunset">
</p>
