<div align="center">

# Task Manager DevOps Platform

**Quy trình DevOps đầy đủ cho một ứng dụng full-stack: hạ tầng dưới dạng mã, CI/CD có kiểm soát, Kubernetes, HTTPS, giám sát và DevSecOps**

[![CI](https://github.com/nhatminh0113/main-dev/actions/workflows/ci.yml/badge.svg?branch=develop)](https://github.com/nhatminh0113/main-dev/actions/workflows/ci.yml)
![Kubernetes](https://img.shields.io/badge/k3s-v1.36.6-326CE5?logo=kubernetes&logoColor=white)
![Helm](https://img.shields.io/badge/Helm-v4.3.1-0F1689?logo=helm&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-1.16.6-7B42BC?logo=terraform&logoColor=white)
![Ansible](https://img.shields.io/badge/Ansible-core%202.21-EE0000?logo=ansible&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-CI%2FCD-2088FF?logo=githubactions&logoColor=white)
<br>
![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-0.143-009688?logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-18.6-4169E1?logo=postgresql&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-Grafana-E6522C?logo=prometheus&logoColor=white)
![Trivy](https://img.shields.io/badge/Trivy-0.76-1904DA?logo=aqua&logoColor=white)

</div>

---

## Mục lục

- [Tổng quan](#tổng-quan)
- [Kiến trúc hệ thống](#kiến-trúc-hệ-thống)
- [Luồng CI/CD](#luồng-cicd)
- [Công nghệ sử dụng](#công-nghệ-sử-dụng)
- [Tính năng chính](#tính-năng-chính)
- [Bảo mật](#bảo-mật)
- [Giám sát và log](#giám-sát-và-log)
- [Cấu trúc thư mục](#cấu-trúc-thư-mục)
- [Bắt đầu nhanh](#bắt-đầu-nhanh)
- [Dựng hạ tầng từ đầu](#dựng-hạ-tầng-từ-đầu)
- [Kết quả kiểm chứng](#kết-quả-kiểm-chứng)
- [Giới hạn đã biết](#giới-hạn-đã-biết)

---

## Tổng quan

Đồ án xây dựng quy trình DevOps cho **Task Manager**, một ứng dụng quản lý công việc gồm giao diện web, API, worker chạy nền và cơ sở dữ liệu. Mỗi thay đổi đi từ commit qua kiểm thử, quét bảo mật, build image, deploy lên staging tự động và lên production sau một bước duyệt thủ công.

Toàn bộ hệ thống chạy trên **một máy ảo Ubuntu 24.04** (4 vCPU, 6 GB RAM) với cluster **k3s** một node. Máy ảo không có IP công khai và không mở cổng Kubernetes API ra ngoài. Việc deploy đi qua một self-hosted runner đặt trong máy ảo.

| Môi trường | Nhánh | Cách deploy | URL (mạng nội bộ) |
|---|---|---|---|
| Staging | `develop` | Tự động sau khi CI xanh | `https://staging.taskapp.internal` |
| Production | `main` | Chờ người duyệt, dùng lại image của staging | `https://app.taskapp.internal` |
| Grafana | | Terraform | `https://grafana.taskapp.internal` |

<div align="center">
<img src="assets/app.png" width="85%" alt="Giao diện Task Manager trên staging">
<br><sub>Giao diện Task Manager trên staging</sub>
</div>

---

## Kiến trúc hệ thống

<div align="center">
<img src="assets/architecture.png" width="100%" alt="Kiến trúc tổng quan">
</div>

Hệ thống gồm ba vùng:

- **Máy dev (Windows + WSL2):** viết mã, push lên GitHub, chạy Ansible qua SSH và Terraform, kubectl, helm qua SSH tunnel tới cổng 6443.
- **GitHub:** repo, GitHub Actions chạy CI trên runner của GitHub, GHCR lưu image.
- **Máy ảo k3s:** self-hosted runner nhãn `vps`, Traefik Ingress, cert-manager với CA nội bộ, các namespace `staging`, `prod`, `monitoring`.

Ứng dụng có bốn thành phần trong mỗi môi trường:

```
Trình duyệt ──HTTPS──> Traefik ─┬─ /      ──> frontend (nginx, React SPA)
                                └─ /api   ──> backend (FastAPI) ──┐
                                                                  ├──> PostgreSQL (StatefulSet, PVC)
                                              worker (hàng đợi) ──┘
```

---

## Luồng CI/CD

<div align="center">
<img src="assets/cicd.png" width="100%" alt="Luồng CI/CD">
</div>

Toàn bộ pipeline nằm trong [`.github/workflows/ci.yml`](.github/workflows/ci.yml).

| Bước | Job | Nội dung |
|---|---|---|
| 1 | `backend` | ruff, pytest với PostgreSQL thật, coverage ≥ 80% |
| 2 | `frontend` | ESLint, Vitest, build |
| 3 | `helm` | `helm lint --strict`, kubeconform cho values staging và prod |
| 4 | `migrations` | Chặn migration xóa, đổi tên, đổi kiểu cột (expand-only) |
| 5 | `ansible`, `terraform` | ansible-lint, syntax-check, `terraform fmt`, `validate`, tflint |
| 6 | `security` | Trivy config và fs, kết quả SARIF lên tab Security |
| 7 | `image` | Build, Trivy quét image, push GHCR tag `sha-<7>` (chỉ khi push) |
| 8 | `deploy-staging` | Runner `vps`: `helm upgrade` tự rollback khi lỗi, smoke test |
| 9 | `deploy-prod` | Chờ duyệt, promote đúng digest của staging, smoke test |

**Build một lần, deploy nhiều nơi.** Image build trên `develop` được gắn thêm tag `tree-<hash>` theo nội dung thư mục ứng dụng. Khi merge lên `main`, pipeline tìm lại tag đó, quét Trivy lần nữa và gắn tag mới cho cùng manifest. Production chạy đúng digest đã chạy trên staging.

---

## Công nghệ sử dụng

| Nhóm | Công nghệ |
|---|---|
| Ứng dụng | React 19, Vite, TypeScript, FastAPI, SQLAlchemy 2, Alembic, PostgreSQL 18.6 |
| Đóng gói | Docker multi-stage, `python:3.12-slim`, `nginx-unprivileged`, Docker Compose |
| Cluster | k3s v1.36.6, Traefik, local-path, Helm v4 |
| Hạ tầng dưới dạng mã | Ansible (máy chủ, k3s, runner), Terraform với backend `kubernetes` (namespace, RBAC, cert-manager, giám sát) |
| CI/CD | GitHub Actions, GHCR, self-hosted runner |
| Chứng chỉ | cert-manager, ClusterIssuer `internal-ca` |
| Giám sát | kube-prometheus-stack 93.3.1 (Prometheus, Grafana, Alertmanager) |
| Bảo mật | Trivy, Dependabot, secret scanning, NetworkPolicy, Pod Security Standards, UFW, fail2ban |

Mọi phiên bản được pin: image, chart, provider, collection, action. Action bên thứ ba pin theo commit SHA.

---

## Tính năng chính

**Ứng dụng**
- Quản lý công việc theo dự án, nhãn, mức ưu tiên, ngày hết hạn, view Hôm nay, Sắp tới, Lịch tuần.
- Thêm nhanh bằng ngôn ngữ tự nhiên tiếng Việt, hiểu ngày, giờ, thời lượng ("3h chiều", "trong 2 tiếng").
- Worker chạy nền xuất CSV, hàng đợi trong PostgreSQL với `FOR UPDATE SKIP LOCKED`.
- Feature flag bật tắt trong Cài đặt, có hiệu lực sau vài giây, không cần deploy lại.

**Vận hành**
- Hai môi trường tách bằng namespace, cấu hình khác nhau qua `values-staging.yaml` và `values-prod.yaml`.
- Rolling update `maxUnavailable: 0`, startup, readiness và liveness probe.
- Deploy lỗi thì Helm tự quay về revision trước.
- Ansible lũy đẳng (`changed=0` khi chạy lại), `terraform plan` sau apply báo "No changes".

---

## Bảo mật

Repo công khai kết hợp self-hosted runner là rủi ro chính, nên hệ thống dùng nhiều lớp độc lập:

| Lớp | Biện pháp |
|---|---|
| Máy chủ | UFW chỉ mở 22, 80, 443. SSH chỉ nhận key, cấm root, fail2ban. Cổng 6443 đóng |
| Runner | User `gh-runner` không sudo, systemd `ProtectSystem=strict`. Pre-job hook từ chối mọi job không phải `push` lên `develop`, `main` của repo này |
| Pipeline | `permissions` tối thiểu cho từng job. Job trên runner `vps` không bao giờ chạy với pull request |
| Cluster | ServiceAccount `deployer` chỉ có quyền trong `staging`, `prod`. Namespace gắn Pod Security Standards |
| Workload | Non-root, `readOnlyRootFilesystem`, drop ALL capabilities, seccomp `RuntimeDefault` |
| Mạng | NetworkPolicy chặn mặc định, chỉ backend và worker vào được PostgreSQL |
| Chuỗi cung ứng | Trivy chặn lỗ hổng HIGH, CRITICAL đã có bản vá. Dependabot hằng tuần. Secret scanning và push protection |
| Secret | Không commit secret: Ansible Vault, GitHub Environment secrets, `terraform.tfvars` nằm trong `.gitignore` |

---

## Giám sát và log

<div align="center">
<img src="assets/monitoring.png" width="100%" alt="Luồng giám sát">
</div>

- **Metric:** backend và worker mở `/metrics`, Prometheus scrape qua ServiceMonitor.
- **Dashboard:** "Taskapp - Overview" gồm request rate, độ trễ p95, tỉ lệ 5xx theo namespace.
- **Cảnh báo:** `BackendDown` (không còn target `up` trong 2 phút), `HighErrorRate` (5xx > 5% trong 5 phút).
- **Log:** mỗi dòng là một JSON ra stdout, có `request_id` lấy từ header `X-Request-ID`, không log mật khẩu hay `Authorization`.

---

## Cấu trúc thư mục

```
.
├── app/
│   ├── backend/            # FastAPI, Alembic, worker, pytest
│   └── frontend/           # React + Vite, Vitest, nginx
├── helm/taskapp/           # Chart ứng dụng, values-staging.yaml, values-prod.yaml, dashboard
├── infra/
│   ├── ansible/            # Playbook và role: common, security, network, k3s, ca_trust, github_runner
│   └── terraform/          # Namespace, RBAC, cert-manager, CA nội bộ, kube-prometheus-stack
├── scripts/                # smoke-test, tunnel, deploy-app, load-test, helm-check, check-migrations
├── .github/
│   ├── workflows/ci.yml    # Toàn bộ pipeline CI/CD
│   └── dependabot.yml
└── docker-compose.yml      # Chạy cả stack trên máy dev
```

---

## Bắt đầu nhanh

Chạy cả stack trên máy dev bằng Docker Compose:

```bash
cp .env.example .env
sed -i "s/^POSTGRES_PASSWORD=.*/POSTGRES_PASSWORD=$(openssl rand -hex 16)/" .env
docker compose up -d --build
docker compose ps                              # 4 service đều healthy
scripts/smoke-test.sh http://localhost:8080
```

Mở http://localhost:8080. API docs ở http://localhost:8080/api/docs.

<details>
<summary><b>Phát triển backend và frontend riêng</b></summary>

```bash
# Backend (WSL)
cd app/backend
python3 -m venv ~/.venvs/taskapp-backend && source ~/.venvs/taskapp-backend/bin/activate
pip install -r requirements-dev.txt
ruff check . && ruff format --check . && pytest
uvicorn app.main:app --reload                  # http://localhost:8000/api/docs

# Frontend
cd app/frontend
npm ci && npm run lint && npm test -- --run && npm run build
npm run dev                                    # http://localhost:5173, /api proxy tới :8000
```

</details>

---

## Dựng hạ tầng từ đầu

Mọi lệnh chạy trong WSL2. Công cụ cài bằng [`scripts/setup-wsl-tools.sh`](scripts/setup-wsl-tools.sh) (kiểm tra SHA-256).

```bash
# 1. Cấu hình máy chủ, cài k3s và CA nội bộ
cd infra/ansible
ansible-galaxy collection install -r requirements.yml
ansible-playbook playbooks/site.yml playbooks/k3s.yml

# 2. Tài nguyên cluster qua SSH tunnel
scripts/tunnel.sh start <vm-ip>
(cd infra/terraform && terraform init && terraform apply)
(cd infra/ansible && ansible-playbook playbooks/ca-trust.yml)          # máy ảo tin CA nội bộ

# 3. Self-hosted runner (token lưu trong Ansible Vault)
(cd infra/ansible && ansible-playbook playbooks/github-runner.yml --ask-vault-pass)

# 4. Push lên develop, pipeline deploy staging
git push origin develop
```

---

## Kết quả kiểm chứng

| Kịch bản | Kết quả |
|---|---|
| Pull request làm test fail | CI đỏ ở pytest, sửa lại thì xanh |
| Push `develop` | Image `sha-*` lên GHCR, staging cập nhật, smoke test pass |
| Merge `main` | Job prod chờ duyệt, digest production trùng staging |
| Readiness probe sai | Deploy đỏ, Helm tự quay về revision trước, staging vẫn chạy bản cũ |
| Scale backend về 0 | `BackendDown` chuyển pending rồi firing, scale lại thì hết |
| Load test | 6010 request trong 180 s trên staging, p95 49,5 ms, không có 5xx |
| Pod lạ gọi PostgreSQL:5432 | Bị NetworkPolicy chặn, Prometheus vẫn scrape được |
| CVE mới trong base image | Trivy chặn image, nâng gói thì CI xanh |
| RAM máy ảo | 55,2% khi chạy đủ hai môi trường và giám sát |

---

## Giới hạn đã biết

- Một node duy nhất, không có tính sẵn sàng cao. Máy ảo chỉ chạy khi máy dev bật.
- Tên miền `.internal` và CA nội bộ nên chỉ máy dev truy cập được.
- ServiceAccount `deployer` tạo được Deployment nên gián tiếp đọc được Secret trong `staging`, `prod`.
- API feature flag và xuất CSV chưa có xác thực.
- Log chưa được gom tập trung, đọc bằng `kubectl logs`.

---

<div align="center">
<sub>Đồ án II · Quy trình DevOps trên k3s với hạ tầng dưới dạng mã và GitHub Actions</sub>
</div>
