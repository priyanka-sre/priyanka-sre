## Priyanka Burkul

Senior SRE / Platform Engineer based in Ireland, with 9+ years of experience. I work with AWS EKS, Kubernetes, Terraform and observability.

**[See my portfolio](https://priyanka-sre.github.io/)** for what each test found, with charts.

### Projects

**EKS platform** ([infrastructure](https://github.com/priyanka-sre/eks-platform-infra) and [GitOps](https://github.com/priyanka-sre/eks-platform-gitops)): Terraform and Argo CD, with signed images, admission policies, burn-rate alerts, TLS and external secrets. The GitOps layer is tested on a temporary `kind` cluster in CI; nothing has run on AWS yet.

**[slo-lab](https://github.com/priyanka-sre/slo-lab)**: learning lab for SLOs and burn-rate alerting with Prometheus and Grafana. Includes [chaos experiments](https://github.com/priyanka-sre/slo-lab/blob/main/docs/chaos.md) run in CI.

![slo-lab architecture](https://raw.githubusercontent.com/priyanka-sre/slo-lab/main/docs/architecture-3d.svg)

[Open the interactive 3D version](https://priyanka-sre.github.io/slo-lab/)

**[disaster-recovery-lab](https://github.com/priyanka-sre/disaster-recovery-lab)**: loses a whole PostgreSQL cluster on `kind`, restores it from backups, and measures recovery time and data loss.

**[kafka-keda-lab](https://github.com/priyanka-sre/kafka-keda-lab)**: three-broker Kafka on `kind` with Strimzi, consumers scaled on lag with KEDA, and failure experiments run in CI.

**[cloud-cost-checker](https://github.com/priyanka-sre/cloud-cost-checker)**: Python tool that flags idle, unused or oversized cloud resources. Its AWS collector is tested with simulated responses only.

**[AI-kubernetes-SRE-agent](https://github.com/priyanka-sre/AI-kubernetes-SRE-agent)**: read-only, rule-based Kubernetes pod diagnosis from status, events and logs.

**[aws-landing-zone](https://github.com/priyanka-sre/aws-landing-zone)**: multi-account AWS landing zone in Terraform, with guardrails and central audit logs. Checked in CI, not yet applied to AWS.

**[terraform-enterprise](https://github.com/priyanka-sre/terraform-enterprise)**: Terraform on Azure with an Azure DevOps pipeline.

**[Kafka-Microservices-Demo](https://github.com/priyanka-sre/Kafka-Microservices-Demo)**: Spring Boot producer and consumer using Kafka and MariaDB.

### Contact

[LinkedIn](https://www.linkedin.com/in/priyanka-burkul)
