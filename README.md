# Vladimir Antropov — Senior DevOps Engineer

> Kubernetes, GitOps, AWS/GCP, Terraform and bare metal: production platforms that are automated, observable and repeatable.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/vladimir-antropov)
[![Email](https://img.shields.io/badge/Email-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:delaverk@gmail.com)
[![Telegram](https://img.shields.io/badge/Telegram-26A5E4?style=flat-square&logo=telegram&logoColor=white)](https://t.me/mike_ainsel)
![Location](https://img.shields.io/badge/Bilbao%2C%20Spain-FFC400?style=flat-square&logo=googlemaps&logoColor=black)
![Work permit](https://img.shields.io/badge/Spanish%20work%20permit-Highly%20Qualified%20Professional-2E7D32?style=flat-square)

## About

Senior DevOps Engineer with 12 years in production infrastructure, the last 4 as the sole infrastructure engineer at [MiLaboratories](https://milaboratories.com), a bioinformatics SaaS company. I run a 19-server Hetzner bare-metal fleet and AWS EKS with ArgoCD GitOps, Terraform and Ansible, plus a self-hosted CI platform for 32 repositories. I built the Helm and IaC delivery that installs the product into customer AWS and GCP accounts in 20–30 minutes, now used by ~30 customers including 4 global top-20 pharma companies.

## Tech Stack

**Cloud & platforms**
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white)
![GCP](https://img.shields.io/badge/GCP-4285F4?style=flat-square&logo=googlecloud&logoColor=white)
![Hetzner](https://img.shields.io/badge/Hetzner-D50C2D?style=flat-square&logo=hetzner&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)

**Containers & orchestration**
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![Helm](https://img.shields.io/badge/Helm-0F1689?style=flat-square&logo=helm&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![k3s](https://img.shields.io/badge/k3s-FFC61C?style=flat-square&logo=k3s&logoColor=black)

**IaC, GitOps & automation**
![ArgoCD](https://img.shields.io/badge/Argo%20CD-EF7B4D?style=flat-square&logo=argo&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-844FBA?style=flat-square&logo=terraform&logoColor=white)
![Ansible](https://img.shields.io/badge/Ansible-EE0000?style=flat-square&logo=ansible&logoColor=white)
![Packer](https://img.shields.io/badge/Packer-02A8EF?style=flat-square&logo=packer&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)

**Observability**
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white)
![VictoriaMetrics](https://img.shields.io/badge/VictoriaMetrics-621773?style=flat-square&logo=victoriametrics&logoColor=white)

**Data & storage**
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![Elasticsearch](https://img.shields.io/badge/Elasticsearch-005571?style=flat-square&logo=elasticsearch&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-FF4438?style=flat-square&logo=redis&logoColor=white)
![Ceph](https://img.shields.io/badge/Rook%20Ceph-EF5C55?style=flat-square&logo=ceph&logoColor=white)

**Languages**
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white)

## Experience

### Senior DevOps / Systems Engineer — MiLaboratories
*Aug 2022 – Present · Remote · Bioinformatics SaaS and self-hosted platform*

Sole infrastructure engineer, responsible for Hetzner bare metal, AWS and GCP, CI/CD, and delivery of the product into customer cloud accounts.

**Platform**

- Built and run a 15-node bare-metal Kubernetes cluster (k3s, Rook Ceph with ~0.5 PB raw storage, GPU nodes) on Hetzner, part of a 19-server fleet that keeps heavy compute and CI off on-demand cloud pricing.
- Added node autoscaling (Karpenter on EKS) and batch job queueing (Kueue) so analysis pipelines get nodes on demand and idle capacity is released automatically.
- Moved all cluster workloads to GitOps: 90+ ArgoCD Applications and 24 ApplicationSets across the EKS and Hetzner clusters, with Renovate keeping charts and images up to date.

**Delivery into customer environments**

- Cut customer installation from a multi-day manual setup to a one-step deployment that installs the full platform into a customer's AWS or GCP account in 20–30 minutes, with least-privilege IAM.
- Support ~30 live customer installations on AWS, GCP, and on-premises Kubernetes, including 4 global top-20 pharma companies.
- Maintain the platform's open-source Helm chart ([Artifact Hub](https://artifacthub.io/packages/helm/platforma/platforma)) and the Terraform and CloudFormation code that provisions the infrastructure around it.

**CI/CD and developer experience**

- Run the CI platform for 32 repositories (~7,500 GitHub Actions runs a month): self-hosted runners on Hetzner Kubernetes (ARC), a Mac mini fleet provisioned with Ansible, and on-demand Windows and Linux runners on EC2.
- Cut median main-branch pipeline time by 33% (9.1 to 6.1 min) and merge-queue time by 44% (3.4 to 1.9 min) by moving CI runners from AWS to the Hetzner cluster.

**Security and access**

- Replaced per-person cloud accounts with organization-wide SSO through Google Workspace, covering cloud consoles, Kubernetes, and dashboards: onboarding and offboarding became a single action.
- Built automated guardrails (git hooks and CI checks backed by a central list of protected terms) that block customer-identifying data from reaching public open-source repositories.

**Observability and incident response**

- Run metrics, logs, and alerting (VictoriaMetrics, VictoriaLogs, Grafana, Vector, Blackbox Exporter), including ZFS and SMART hardware alerts on bare metal.
- Own on-call and incident response for production and customer deployments, including root-cause analysis and runbooks.

### Senior Systems Engineer (DevOps) — EPAM Systems
*Nov 2018 – Aug 2022 · Clients: Amway, Clarivate*

- Automated AWS infrastructure for Kubernetes workloads across test, development, and production, supporting Amway's move to a microservice architecture.
- Built scalable CI pipelines for both clients; for Amway, made CI more than 3× faster by migrating the pipelines to GitHub Actions.
- Made CI/CD, Terraform-based IaC, immutable images (Packer), and quality gates the default delivery model on client projects.
- Troubleshot performance bottlenecks across environments and wrote the runbooks and guides the delivery teams worked from.
- Led a team of 3 engineers for a year: mentored new joiners and was the direct technical contact for clients and vendors.

### Systems Engineer — IQMEN IBS
*May 2014 – Nov 2018 · Telecom client*

- Designed and deployed scalable Elasticsearch and Hadoop (Cloudera CDH, Spark) clusters on self-provisioned bare-metal servers and networks.
- Owned database operations (PostgreSQL, Oracle): capacity planning, backups, scheduled maintenance, and performance tuning.
- Built high-availability load balancing with HAProxy and Keepalived; monitoring with Zabbix.
- Led a team of 3 engineers for 2 years.

## Education

**Moscow State University of Information Technologies, Radio Engineering and Electronics (MIREA)** — 2011
Specialist degree (5-year), Automated Information Processing and Control Systems.

## Languages

Russian (native) · English (C1) · Spanish (B1) · Norwegian (A2)

📄 Full CV as PDF: [Vladimir-Antropov-CV.pdf](Vladimir-Antropov-CV.pdf)
