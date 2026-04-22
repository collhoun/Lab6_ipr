# Приложение для курса

Структурированное приложение (frontend + backend) с отдельными Helm и Kustomize конфигурациями для разных окружений (DEV и PROD).

## Структура

```
app/
├── README.md
└── k8s/
    ├── helm/
    │   └── myapp/
    │       ├── Chart.yaml
    │       ├── values.yaml
    │       ├── values-dev.yaml
    │       ├── values-prod.yaml
    │       └── templates/
    │           ├── configmap.yaml
    │           ├── secret.yaml
    │           ├── backend-deployment.yaml
    │           ├── backend-service.yaml
    │           ├── frontend-deployment.yaml
    │           └── frontend-service.yaml
    └── kustomization/
        ├── base/
        │   ├── configmap.yaml
        │   ├── secret.yaml
        │   ├── backend-deployment.yaml
        │   ├── backend-service.yaml
        │   ├── frontend-deployment.yaml
        │   ├── frontend-service.yaml
        │   └── kustomization.yaml
        └── overlays/
            ├── dev/
            │   └── kustomization.yaml
            └── prod/
                └── kustomization.yaml
```

## Важно

**Манифесты БД НЕ включены** в этот каталог. База данных управляется отдельным репозиторием инфраструктуры (`postgres-infra/`).

## Контракт с инфраструктурой

DATABASE_URL передаётся через Secret и должен совпадать с контрактом в [postgres-infra/CONTRACT.md](../postgres-infra/CONTRACT.md).

**DEV пример:**
```
postgresql://postgres:postgres@postgres:5432/support_bot?sslmode=disable
```

**PROD пример:**
```
postgresql://postgres:SECURE_PASSWORD@postgres-0.postgres.telegram-prod.svc.cluster.local:5432/support_bot?sslmode=disable
```

## Развертывание

### DEV — Helm

```bash
helm install myapp ./k8s/helm/myapp/ \
  --namespace telegram-demo --create-namespace \
  --values ./k8s/helm/myapp/values-dev.yaml
```

### DEV — Kustomize

```bash
kubectl apply -k ./k8s/kustomization/overlays/dev
```

### PROD — Helm

```bash
helm install myapp ./k8s/helm/myapp/ \
  --namespace telegram-prod --create-namespace \
  --values ./k8s/helm/myapp/values-prod.yaml
```

### PROD — Kustomize

```bash
kubectl apply -k ./k8s/kustomization/overlays/prod
```

## Проверка health-checks

```bash
# Backend health-check
kubectl port-forward -n telegram-demo svc/myapp-backend 8080:8080 &
curl http://localhost:8080/health

# Frontend доступ (если возможно)
kubectl port-forward -n telegram-demo svc/myapp-frontend 3000:3000 &
# Откройте http://localhost:3000 в браузере
```

## Удаление

```bash
# Helm
helm uninstall myapp --namespace telegram-demo

# Kustomize
kubectl delete -k ./k8s/kustomization/overlays/dev

# Удалить namespace
kubectl delete namespace telegram-demo
```

