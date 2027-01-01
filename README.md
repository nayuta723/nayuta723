[![youki](https://img.shields.io/badge/youki-Committer-000?style=flat-square&logo=rust)](https://github.com/youki-dev/youki)
[![Blog](https://img.shields.io/badge/Blog-CyberAgent%20Developers-2C8C3C?style=flat-square)](https://developers.cyberagent.co.jp/blog/archives/author/yutanagai/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-yuta--nagai-0A66C2?style=flat-square)](https://www.linkedin.com/in/yuta-nagai-01a846230)

# Profile

**Yuta Nagai / 長井 佑太**

**Platform Software Engineer** - Kubernetes, KaaS, Container Runtime, Go, Rust

I develop and operate AKE, the managed Kubernetes service on CyberAgent's private cloud, at CIU (CyberAgent group Infrastructure Unit). In open source, I am a committer of [youki](https://github.com/youki-dev/youki), an OCI container runtime written in Rust and a CNCF Sandbox project. My work spans the Kubernetes stack, from cluster provisioning down to the container runtime.

## Skills

### Core Expertise

- **Kubernetes Platform:** Kubernetes, Cluster API, Custom Controllers, etcd, cluster lifecycle management and upgrades
- **Container Runtime:** youki, containerd, runc, OCI Runtime Spec, CRIU
- **Linux:** namespaces, cgroups, seccomp, systemd
- **Programming:** Go, Rust

### Production Experience

- **Network:** Cilium (DSR / SNAT load balancing), Calico, Envoy Gateway, Ingress NGINX, CoreDNS
- **Observability:** Prometheus, VictoriaMetrics, Grafana, Loki
- **IaC / GitOps / CI:** Argo CD, Helm, Kustomize, Terraform, GitHub Actions, Prow
- **Database:** MySQL, SQL
- **AI Agent:** Claude Code

### Development & Evaluation

- **Programming:** Python
- **Public Cloud:** Google Cloud, AWS
- **Tracing / RPC:** OpenTelemetry, gRPC

## Experience

### 2024/04 - Present | CyberAgent, Inc. - CIU, AKE team

- **Cluster API provider for a new region:** Main developer of a provider, built from scratch, that provisions Kubernetes clusters on Cycloud Compute, our in-house VM API.
- **Project leadership:** Drove KaaS development for the new region as de facto project manager, tracking progress and removing blockers.
- **Cluster security:** Developed the Secret encryption feature and rolled it out to existing clusters.
- **Cilium operations:** Built a program that drains Pods from each Node before restarting Cilium, applying a disruptive configuration change without network downtime.

## Open Source

### [youki](https://github.com/youki-dev/youki) - Committer

Contributor (2025/02) → Reviewer (2026/01) → [Committer (2026/07)](https://github.com/youki-dev/youki/pull/3642)

- **Checkpoint / Restore:** [basic restore implementation](https://github.com/youki-dev/youki/pull/3429), [external namespace support with CRIU](https://github.com/youki-dev/youki/pull/3495), [integration tests](https://github.com/youki-dev/youki/pull/3448)
- **Network devices:** [Linux network device support](https://github.com/youki-dev/youki/pull/3163)
- **cgroups:** [DeviceAllow / DevicePolicy support in the systemd cgroup manager](https://github.com/youki-dev/youki/pull/3721)
- **Release:** [v0.7.0 preparation](https://github.com/youki-dev/youki/pull/3655)

[All my pull requests to youki](https://github.com/youki-dev/youki/pulls?q=is%3Apr+author%3Anayuta723)

## Talks

### 2026/09 | Platform Engineering Kaigi 2026

Sponsor session, co-presented with [Tomofumi Kondo](https://github.com/TOMOFUMI-KONDO).

- Toward a Private Cloud That Can Be Offered Semi-Permanently: API Abstraction and Platform Design for Hardware Generation Changes (in Japanese): [Session](https://www.cnia.io/pek2026/sessions/6cdf37c7-a461-455e-abda-c0baa3e4047a/) / [Slides](https://speakerdeck.com/tomokon/haneikyuuteki-ni-teikyou-shi-tsuzukerareru-o-mezashi-te-riyousha-no-ninchi-fuka-o-osaeru-api-chuushouka-to-hadowea-sedai-koutai-no-kiban-sekkei)

### 2026/07 | KubeCon + CloudNativeCon Japan 2026

Project Lightning Talk, representing youki.

- youki: What's New and What's Next?: [Session](https://events.linuxfoundation.org/archive/2026/kubecon-cloudnativecon-japan/program/schedule/?id=1228174)

### 2025/09 | Kubernetes Meetup Tokyo #71

- Lightning talk on enabling Secret encryption on existing clusters (in Japanese): [Event](https://k8sjp.connpass.com/event/365262/) / Slides: TBD

## Writing

### CyberAgent Developers Blog

- Inside Cycloud's New Platform, Part 7: KaaS (in Japanese): https://developers.cyberagent.co.jp/blog/archives/64884/
- Evaluating Satellite Communications for Video Streaming During Disasters (co-authored, in Japanese): https://developers.cyberagent.co.jp/blog/archives/53013/

### Personal Blog

Featured articles:

- Why nslookup Crashes in Pods on Ubuntu 26.04: How AppArmor Works and Denials Caused by Stacking (in Japanese): https://zenn.dev/yuta7/articles/ubuntu2604-apparmor-stack-signal
- How kube-apiserver Starts Its Server (in Japanese): https://qiita.com/nayuta723/items/53f1fdfe8ce356f8d517

All articles: [Zenn](https://zenn.dev/yuta7) / [Qiita](https://qiita.com/nayuta723)

## Personal Projects

- TBD

## Awards

Internal awards at CIU, CyberAgent (40+ members).

- **2026/12 |** MVP Nominee (one of 5 nominees) - Recognized for leading the AKE team as deputy product owner and improving reliability across the private cloud.
- **2026/07 |** Impact Award (成果インパクト賞, one of 2 recipients) - Recognized for engineering contributions to the launch of the new region, as deputy product owner of AKE and a developer of Cycloud Compute.

## Certifications

- **2025/09 |** Google Cloud Certified – Professional Cloud Architect

## Stats

![GitHub profile details](https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=nayuta723&theme=gruvbox)
