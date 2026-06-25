# SRE Case — reservation-api reliability incident

[![CI](https://github.com/chris-amaral/sre-reservation-api-case/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/chris-amaral/sre-reservation-api-case/actions/workflows/ci.yml)

> Case técnico pessoal de **SRE / Platform Engineering**. Cenário: um serviço fictício
> `reservation-api` ficou instável após um deploy. Aqui eu diagnostico o incidente, corrijo o
> caminho de confiabilidade em Kubernetes, defino SLO com error budget, endureço a
> infraestrutura-alvo (AWS/EKS via Terraform), monto CI/CD e prototipo IA para reduzir toil.
>
> **Resposta principal e detalhada:** [`SOLUTION.md`](./SOLUTION.md).

## O que este case demonstra

| Área | Entrega |
| --- | --- |
| **Diagnóstico de incidente** | 5 regressões de um deploy correlacionadas às evidências (logs, eventos, métricas, diff) |
| **Confiabilidade K8s** | Probes, requests/limits, rollout zero-downtime, HPA, PDB, securityContext, graceful shutdown, NetworkPolicy |
| **SLO / Observabilidade** | 2 SLIs, SLO 99,5% + error budget, alertas por **burn rate multi-janela**, dashboard Grafana, runbook |
| **IaC AWS/EKS** | Terraform com IRSA, KMS, endpoint privado, node group, VPC flow logs — `fmt`/`validate` OK (sem `apply`) |
| **CI/CD + Segurança** | GitHub Actions: pytest, kubeconform, terraform validate, **Trivy + Checkov + tflint** (hardening tratado) |
| **Carga** | Teste **k6** provando o SLO (p95 126,94ms, 0% de erro em 10.894 reqs) |
| **IA para toil** | Agente de triagem de incidente com **redação de PII** e humano no loop |

## Resultado (antes × depois, validado em kind)

| Métrica | Incidente | Após correção |
| --- | --- | --- |
| Pods | `Ready=False`, 7 restarts | Running, **0 restarts** |
| 5xx sob carga | 8,2% | **0,00%** |
| p95 | 3100ms | **126,94ms** |
| HPA | `missing request for cpu` | `ScalingActive: True` |

## Como rodar localmente

```bash
# Testes
python3 -m venv .venv && . .venv/bin/activate
pip install -r app/requirements.txt && PYTHONPATH=. pytest app/tests -q

# API + Kubernetes local (kind)
docker compose up --build -d
make kind-create && make kind-load && make k8s-apply && make k8s-status

# Terraform (valida, sem apply)
cd infra/terraform && terraform fmt -check && terraform init -backend=false && terraform validate

# Carga
k6 run loadtest/k6-script.js
```

Passo a passo completo e evidências de execução: [`docs/evidencias-testes.md`](./docs/evidencias-testes.md).

---

> Projeto de estudo/portfólio. Não cria recursos cloud reais e não contém dados sensíveis.
