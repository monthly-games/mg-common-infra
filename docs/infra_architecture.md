# 인프라 아키텍처

## 전체 구조

```
                    ┌─────────────────┐
                    │   Cloud CDN     │
                    └────────┬────────┘
                             │
                    ┌────────▼────────┐
                    │  Load Balancer  │
                    └────────┬────────┘
                             │
           ┌─────────────────┼─────────────────┐
           │                 │                 │
    ┌──────▼──────┐   ┌──────▼──────┐   ┌──────▼──────┐
    │  Cloud Run  │   │  Cloud Run  │   │   Firebase  │
    │   (API)     │   │  (Batch)    │   │  Functions  │
    └──────┬──────┘   └──────┬──────┘   └──────┬──────┘
           │                 │                 │
           └─────────────────┼─────────────────┘
                             │
                    ┌────────▼────────┐
                    │   Firestore     │
                    └────────┬────────┘
                             │
                    ┌────────▼────────┐
                    │    BigQuery     │
                    └─────────────────┘
```

## GCP 리소스

### Firebase
- Authentication: 사용자 인증
- Firestore: 게임 데이터 저장
- Cloud Storage: 에셋 저장
- Remote Config: 원격 설정
- Cloud Messaging: 푸시 알림

### Cloud Run
- API 서버
- 배치 작업 서버

### BigQuery
- 분석 데이터 저장
- GA4 데이터 연동

### Cloud Monitoring
- 로그 수집
- 알림 설정
- 대시보드

## 환경 분리

| 리소스 | Dev | Staging | Prod |
|--------|-----|---------|------|
| Firebase Project | mg-dev | mg-staging | mg-prod |
| BigQuery Dataset | analytics_dev | analytics_staging | analytics_prod |
| Cloud Run | 1 인스턴스 | 2 인스턴스 | 오토스케일 |
