# mg-common-infra

Terraform 모듈, 공통 GCP/Firebase 인프라 정의

## 구조

```
mg-common-infra/
  ├─ terraform/
  │   ├─ modules/
  │   │   ├─ firebase_project/     # Firebase 프로젝트 모듈
  │   │   ├─ bigquery_dataset/     # BigQuery 데이터셋 모듈
  │   │   ├─ cloud_run_service/    # Cloud Run 서비스 모듈
  │   │   └─ monitoring_alerts/    # 모니터링 알림 모듈
  │   └─ env/
  │       ├─ dev/                  # 개발 환경
  │       ├─ staging/              # 스테이징 환경
  │       └─ prod/                 # 프로덕션 환경
  ├─ scripts/
  │   └─ plan_apply.sh            # Terraform 실행 스크립트
  ├─ docs/
  │   └─ infra_architecture.md    # 인프라 아키텍처 문서
  ├─ .github/workflows/infra-ci.yml
  └─ README.md
```

## 사용법

### 게임 레포에서 submodule로 추가

```bash
git submodule add git@github.com:monthly-games/mg-common-infra.git common/infra
```

### Terraform 실행

```bash
cd terraform/env/dev
terraform init
terraform plan
terraform apply
```

## 환경별 설정

| 환경 | 용도 |
|------|------|
| dev | 개발/테스트 |
| staging | QA/스테이징 |
| prod | 프로덕션 |
