<div align="center">

# Nicolas Teixeira 🚀

### Systems & Platform Engineer | Cloud-Native Infrastructure | AI/ML Operations

[![Location](https://img.shields.io/badge/Location-Columbus%2C%20OH-3498db?style=flat-square&logo=google-maps)](https://maps.google.com)
[![Email](https://img.shields.io/badge/Contact-Email-blue?style=flat-square&logo=gmail)](mailto:careers@nick-t.net)
[![Portfolio](https://img.shields.io/badge/Portfolio-Nick%20Teixeira-58a6ff?style=flat-square&logo=githubpages)](https://nick-t.net)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Nicolas%20Teixeira-0077B5?style=flat-square&logo=linkedin)](https://linkedin.com/in/nicolasdealmeidateixeira)
[![Masters](https://img.shields.io/badge/M.S.%20Degree-Software%20Engineering%20%26%20DevOps-27ae60?style=flat-square)](https://www.wgu.edu)

<!-- Typing Effect Banner -->
<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=20&duration=3000&pause=1000&color=4285F4&center=true&vCenter=true&width=700&lines=5%2B+Years+Enterprise+Cloud+Infrastructure;Kubernetes+%7C+AWS+%7C+Azure+%7C+AI%2FML+Ops;Multi-Cluster+AI+Inference+Architecture;Leading+%2430M%2B+Programs+for+Delta+%26+United" alt="Typing SVG" />

---

### 🎯 Architecting Mission-Critical Infrastructure | $30M+ United Airlines Program Lead

**Systems Engineer** directing enterprise-scale cloud infrastructure, Kubernetes orchestration, and distributed AI/ML platforms for global aviation & fintech sectors. Proven expertise in hybrid cloud migrations, containerized platforms, and identity-at-scale systems.

**Recent Wins:**
- ✈️ **$30M United Airlines Program** — Architected Kubernetes-based infrastructure supporting real-time aircraft operations
- 🚀 **Delta Airlines Migration** — Led AWS on-premises-to-cloud migration with production-grade networking
- 🤖 **Multi-Cluster AI Inference** — Building distributed LLM serving across Mac mini + ROCm AMD VM cluster with llama.cpp, vLLM, SGLang, LMStudio
- 🔐 **Enterprise SSO** — Designed Keycloak identity platform integrating customer Active Directory for 1000+ users

</div>

---

## 🛠️ Technical Expertise

### 🤖 AI/ML Infrastructure & Multi-Cluster Orchestration
* **Distributed AI Inference:** Multi-cluster LLM serving with **llama.cpp, vLLM, SGLang, LMStudio, LiteLLM** frameworks
* **Multi-Device GPU Acceleration:** Mac mini (LMStudio) + AMD ROCm VM cluster for diverse inference workloads, quantization strategies, and model optimization
* **AI Stack Architecture:** Docker containerization, Proxmox virtualization, NFS/ZFS hybrid storage, VRAM management, and ComfyUI image generation pipelines
* **Edge Serverless AI & RAG:** Cloudflare Pages Functions + Workers AI (`Llama 3.3 70B`), build-time RAG indexing over GitHub & portfolio data, and OWASP LLM Top 10 guardrails (`LLM01` context delimiters, zero tool execution, Origin/rate limits)
* **Production Observability:** Real-time metrics (Prometheus, Grafana, Loki) for hardware health, latency analysis, model throughput, and inference SLAs

### ☁️ Cloud & Enterprise Architecture
* **Multi-Cloud Platforms:** AWS (EKS, VPC, IAM, security groups) · Azure (VM, VNet, NSG, RBAC) · Hybrid cloud topology design
* **Infrastructure as Code (IaC):** Modular Terraform modules · Ansible automation · GitHub Actions CI/CD pipelines · Proxmox HCL automation
* **Containerization & Orchestration:** Docker · Kubernetes (EKS/AKS) · Podman · Microservices architecture · WSL deployment strategies

### 🛡️ Identity, Security & Zero Trust
* **Enterprise Identity Management:** Keycloak integration · SAML/LDAP/Active Directory federation · Single sign-on (SSO) at enterprise scale
* **Secure Remote Access:** Cloudflare Tunnels with TLS termination · Tailscale reverse proxies · Zero Trust network architecture
* **Network Segmentation:** VPC topology design · security group policies · VLAN isolation · enterprise firewall configuration

### 📊 Observability & SRE
* **Monitoring & Alerting:** Prometheus metrics collection · Grafana dashboards · Loki log aggregation · custom alerting rules
* **Production Incident Response:** Cross-functional troubleshooting · preventive measure implementation · reducing MTTR
* **SLA & Compliance:** High-availability architectures · financial services regulatory requirements · real-time operational dashboards

---

## 📂 Featured Projects

### 🔭 [Portfolio OS & NicolAIs Bot](https://nick-t.net) | Ubuntu-Themed Interactive Portfolio & Serverless RAG Assistant
* **Serverless Edge AI:** Built **NicolAIs Bot** on **Cloudflare Pages Functions** + **Cloudflare Workers AI** (`Llama 3.3 70B`) with zero cold-start server management
* **Build-Time RAG Pipeline:** Automated indexer (`scripts/build-rag.mjs`) parsing portfolio resume/skills and public GitHub repository READMEs into structured retrieval chunks
* **OWASP LLM Security:** Hardened against prompt injection (`LLM01`), XSS (`LLM05` safe React linkification), excessive agency (`LLM06` zero tools), and abuse (`LLM10` edge Origin + rate/token caps)

### 🔭 [AI Stack](https://github.com/nicolasnkGH/ai-stack) | Self-Hosted GPU-Accelerated AI Platform
*Production-grade containerized platform for operating and evaluating GPU-accelerated AI workloads at scale.*
* **Tech Stack:** Docker Compose · Kubernetes · Proxmox VE · NVIDIA CUDA · NFS/ZFS hybrid storage · OpenWebUI · ComfyUI
* **Highlights:** Ollama LLM engine, RAG via SearXNG, image generation workflows, OpenAI-compatible APIs, Cloudflare Tunnel secure access, quantization optimization

### 🔭 [StarGazer](https://github.com/nicolasnkGH/stargazer) | Personal Observatory Dashboard
*Serverless stargazing platform with real-time weather AI evaluation and astrophotography FOV planning.*
* **Tech Stack:** Python (FastAPI) · Three.js (3D celestial models) · D3-Celestial · Google Gemini 2.5 Flash · Cloudflare Pages · Google Cloud Run
* **Highlights:** Dynamic light pollution filtering (Bortle Class), AI weather evaluation, PWA push notifications, native mobile support

### 🏗️ [Proxmox Automation](https://github.com/nicolasnkGH/proxmox-automation) | Enterprise HA Cluster IaC
*HCL-based infrastructure-as-code templates for deploying production Proxmox virtualized infrastructure at scale.*
* **Tech Stack:** HCL (Terraform) · Ansible · PowerShell · Docker Compose · ZFS · High Availability clustering
* **Highlights:** Automated multi-node cluster provisioning, storage configuration, HA failover, zero-downtime deployments

### 🌐 [Home Networking Setup](https://github.com/nicolasnkGH/home-networking-setup) | Enterprise-Grade Home Lab
*Production-grade hybrid networking architecture simulating Fortune 500 enterprise infrastructure at home lab scale.*
* **Tech Stack:** Proxmox VE · UniFi · Technitium DNS · Cloudflare Tunnel · Apache Guacamole · Nginx Proxy Manager
* **Highlights:** Split-horizon DNS, centralized SSL management, private access tunnels, network segmentation, disaster recovery scenarios

### 📊 [Monitoring Stack](https://github.com/nicolasnkGH/monitoring-stack) | Full Observability Platform
*Prometheus, Grafana, and Alertmanager deployment for centralized monitoring and visualization of infrastructure and applications.*
* **Tech Stack:** Prometheus · Grafana · Alertmanager · Node Exporter · Shell scripting
* **Highlights:** Multi-source metrics collection, custom dashboards, alerting rules, visualization pipelines

---

## 💻 Tech Stack & Tools

<div align="center">

| Category | Technologies |
| :--- | :--- |
| **Cloud Platforms** | ![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazon-aws&logoColor=white) ![Azure](https://img.shields.io/badge/Azure-0089D6?style=flat-square&logo=microsoft-azure&logoColor=white) ![Google Cloud](https://img.shields.io/badge/GCP-4285F4?style=flat-square&logo=google-cloud&logoColor=white) |
| **AI/ML Inference** | ![llama.cpp](https://img.shields.io/badge/llama.cpp-FF6B6B?style=flat-square&logo=openai&logoColor=white) ![vLLM](https://img.shields.io/badge/vLLM-4285F4?style=flat-square) ![SGLang](https://img.shields.io/badge/SGLang-FF6B6B?style=flat-square) ![LMStudio](https://img.shields.io/badge/LMStudio-9F7AEA?style=flat-square) ![LiteLLM](https://img.shields.io/badge/LiteLLM-4285F4?style=flat-square) ![Cloudflare Workers AI](https://img.shields.io/badge/Cloudflare_Workers_AI-F38020?style=flat-square&logo=cloudflare&logoColor=white) ![Serverless RAG](https://img.shields.io/badge/Serverless_RAG-10B981?style=flat-square) ![OWASP LLM Security](https://img.shields.io/badge/OWASP_LLM_Security-DC2626?style=flat-square) |
| **Container & Orchestration** | ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white) ![Podman](https://img.shields.io/badge/Podman-892CA0?style=flat-square&logo=podman&logoColor=white) |
| **Infrastructure as Code** | ![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=flat-square&logo=terraform&logoColor=white) ![Ansible](https://img.shields.io/badge/Ansible-EE0F0F?style=flat-square&logo=ansible&logoColor=white) ![Helm](https://img.shields.io/badge/Helm-0F1689?style=flat-square&logo=helm&logoColor=white) |
| **CI/CD & Automation** | ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=github-actions&logoColor=white) ![Azure DevOps](https://img.shields.io/badge/Azure_DevOps-0078D4?style=flat-square&logo=azure-devops&logoColor=white) |
| **Languages** | ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![PowerShell](https://img.shields.io/badge/PowerShell-5391FE?style=flat-square&logo=powershell&logoColor=white) ![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnu-bash&logoColor=white) ![SQL](https://img.shields.io/badge/SQL-336791?style=flat-square&logo=postgresql&logoColor=white) |
| **Observability & Monitoring** | ![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white) ![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white) ![Loki](https://img.shields.io/badge/Loki-E6522C?style=flat-square&logo=grafana&logoColor=white) |
| **Security & Identity** | ![Keycloak](https://img.shields.io/badge/Keycloak-A6008B?style=flat-square&logo=keycloak&logoColor=white) ![Cloudflare](https://img.shields.io/badge/Cloudflare-F38020?style=flat-square&logo=cloudflare&logoColor=white) ![Tailscale](https://img.shields.io/badge/Tailscale-000000?style=flat-square&logo=tailscale&logoColor=white) |
| **Virtualization** | ![Proxmox](https://img.shields.io/badge/Proxmox%20VE-E47911?style=flat-square) ![NVIDIA CUDA](https://img.shields.io/badge/NVIDIA%20CUDA-76B900?style=flat-square&logo=nvidia&logoColor=white) ![AMD ROCm](https://img.shields.io/badge/AMD%20ROCm-ED1C24?style=flat-square) |

</div>

---

## 📊 GitHub Performance

<div align="center">
  <table border="0">
    <tr>
      <td>
        <img height="180em" src="https://github-readme-stats-one.vercel.app/api?username=nicolasnkGH&show_icons=true&theme=tokyonight&include_all_commits=true&count_private=true" alt="Nicolas's GitHub Stats" />
      </td>
      <td>
        <img height="180em" src="https://github-readme-stats-one.vercel.app/api/top-langs/?username=nicolasnkGH&layout=compact&theme=tokyonight&hide=html,css" alt="Nicolas's Top Languages" />
      </td>
    </tr>
  </table>
  
  <p>
    <img src="https://github-readme-streak-stats.herokuapp.com/?user=nicolasnkGH&theme=tokyonight" alt="GitHub Streak" />
  </p>

  <p>
    <img src="https://github-readme-activity-graph.vercel.app/graph?username=nicolasnkGH&theme=tokyonight" alt="Nicolas's Contribution Activity Graph" width="100%" />
  </p>
</div>

---

## 🎓 Education

* **M.S. in Software Engineering & DevOps Engineering**
  * *Western Governors University* | *Graduated June 2026*
  * **Focus:** Scaling distributed systems, cloud security, Infrastructure as Code, virtualization platforms, enterprise architecture
  * **Thesis Work:** Enterprise-scale Kubernetes optimization, cloud migration strategy frameworks
  
* **B.S. in Computer Science**
  * *University of the People* | *Completed August 2024*
  * **Focus:** Systems design, data structures, algorithms, software engineering principles

---

## 🌍 Languages

* **English** — Native / Bilingual Proficiency
* **Portuguese** — Native / Bilingual Proficiency  
* **Spanish** — Professional Working Proficiency

---

## 🚀 Current Focus

* 🎯 Building multi-cluster AI inference systems across heterogeneous hardware (Mac mini, ROCm AMD GPU)
* 🤖 Optimizing quantization strategies for diverse LLM deployment frameworks
* ☁️ Scaling Kubernetes platforms for enterprise clients
* 🔐 Zero Trust security architecture implementation
* 📊 Building observability-first infrastructure

---

## 📬 Let's Connect

<div align="center">

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/nicolasdealmeidateixeira)
[![Email](https://img.shields.io/badge/careers@nick--t.net-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:careers@nick-t.net)
[![Portfolio](https://img.shields.io/badge/Portfolio-58a6ff?style=for-the-badge&logo=github&logoColor=white)](https://nick-t.net)

**Open to opportunities in:** Cloud Infrastructure | Platform Engineering | Kubernetes | DevOps | AI/ML Operations | Enterprise Architecture

</div>

---

<div align="center">
  <img src="https://visitor-badge.laobi.icu/badge?page_id=nicolasnkGH.nicolasnkGH" alt="Visitor Count" />
  
  <p><em>Last updated: August 2026 — Always learning, always building 🔧</em></p>
</div>