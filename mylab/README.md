# Лабораторная работа: Инфраструктура и приложение в K8s

Полная реализация разделения ответственности между инфраструктурой (PostgreSQL) и приложением (фронтенд + бэкенд).

## Структура проекта

```
mylab/
├── postgres-infra/              # Инфраструктура (только БД)
│   ├── CONTRACT.md              # Контракт для приложения
│   ├── README.md                # Документация инфраструктуры
│   └── k8s/
│       ├── helm/
│       │   └── postgres/
│       │       ├── Chart.yaml
│       │       ├── values.yaml
│       │       ├── values-dev.yaml
│       │       ├── values-prod.yaml
│       │       └── templates/
│       │           ├── configmap.yaml
│       │           ├── secret.yaml
│       │           ├── service.yaml
│       │           └── statefulset.yaml
│       └── kustomization/
│           ├── base/
│           │   ├── kustomization.yaml
│           │   ├── postgres-service.yaml
│           │   ├── postgres-statefulset.yaml
│           │   └── secret.yaml
│           └── overlays/
│               ├── dev/
│               │   ├── kustomization.yaml
│               │   └── secret.yaml
│               └── prod/
│                   ├── kustomization.yaml
│                   └── secret.yaml
│
└── app/                         # Приложение (фронтенд + бэкенд)
    ├── README.md                # Документация приложения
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
            │   ├── kustomization.yaml
            │   ├── configmap.yaml
            │   ├── secret.yaml
            │   ├── backend-deployment.yaml
            │   ├── backend-service.yaml
            │   ├── frontend-deployment.yaml
            │   └── frontend-service.yaml
            └── overlays/
                ├── dev/
                │   └── kustomization.yaml
                └── prod/
                    └── kustomization.yaml
```

## Требования

- Kubernetes кластер (Docker Desktop, Minikube, KinD и т.д.) с поддержкой StorageClass
- `kubectl` >= 1.20
- `helm` >= 3.0 (для Helm-варианта развертывания)

Проверка:
```bash
kubectl cluster-info
kubectl get storageclass
helm version
```

---

## Порядок развертывания

### 1 Создание namespace и развертывание инфраструктуры

**DEV окружение:**

```bash
# Кластер должен быть запущен
# Создаём namespace
kubectl create namespace telegram-demo

# Вариант A: Helm
helm install postgres-infra ./postgres-infra/k8s/helm/postgres/ \
  --namespace telegram-demo \
  --values ./postgres-infra/k8s/helm/postgres/values-dev.yaml

# ИЛИ Вариант B: Kustomize
kubectl apply -k ./postgres-infra/k8s/kustomization/overlays/dev
```

**PROD окружение (опционально):**

```bash
kubectl create namespace telegram-prod

# Helm
helm install postgres-infra ./postgres-infra/k8s/helm/postgres/ \
  --namespace telegram-prod \
  --values ./postgres-infra/k8s/helm/postgres/values-prod.yaml

# ИЛИ Kustomize
kubectl apply -k ./postgres-infra/k8s/kustomization/overlays/prod
```

### 2️ Проверка готовности БД

```bash
# Проверить статус Pod
kubectl get pods -n telegram-demo
kubectl get pods -n telegram-prod  # если используется prod

# Дождаться готовности (может занять 30-60 секунд)
kubectl wait --for=condition=ready pod/postgres-0 -n telegram-demo --timeout=300s
```

Вывод должен показать: `postgres-0   1/1     Running   0          ...`

### 3 Развертывание приложения

**DEV окружение:**

```bash
# Вариант A: Helm
helm install myapp ./app/k8s/helm/myapp/ \
  --namespace telegram-demo \
  --values ./app/k8s/helm/myapp/values-dev.yaml

# ИЛИ Вариант B: Kustomize
kubectl apply -k ./app/k8s/kustomization/overlays/dev
```

**PROD окружение (опционально):**

```bash
# Helm
helm install myapp ./app/k8s/helm/myapp/ \
  --namespace telegram-prod \
  --values ./app/k8s/helm/myapp/values-prod.yaml

# ИЛИ Kustomize
kubectl apply -k ./app/k8s/kustomization/overlays/prod
```

### 4 Проверка статуса приложения

```bash
# Просмотр всех ресурсов в namespace
kubectl get all -n telegram-demo

# Проверить Deployments
kubectl get deployments -n telegram-demo
kubectl get pods -n telegram-demo

# Просмотр логов
kubectl logs -n telegram-demo deployment/myapp-backend
kubectl logs -n telegram-demo deployment/myapp-frontend
```

---

##  Проверка health-checks и функциональности

### Backend health-check

```bash
# Переадресация портов (в отдельном терминале)
kubectl port-forward -n telegram-demo svc/myapp-backend 8080:8080 &

# Проверить health-check
curl http://localhost:8080/health

# Ожидаемый ответ:
# {"status":"ok"}  или аналогичный ответ backend'а
```

### Frontend доступ

```bash
# Переадресация портов (в отдельном терминале)
kubectl port-forward -n telegram-demo svc/myapp-frontend 3000:3000 &

# Открыть в браузере
# http://localhost:3000
```

### Проверка подключения к БД

```bash
# Подключиться к PostgreSQL pod
kubectl exec -it -n telegram-demo pod/postgres-0 -- psql -U postgres -d support_bot -c "SELECT 1;"

# Ожидаемый ответ:
#  ?column?
# ----------
#        1
# (1 row)
```

### Просмотр переменных в приложении

```bash
# Backend
kubectl exec -n telegram-demo deployment/myapp-backend -- env | grep DATABASE_URL

# Frontend
kubectl exec -n telegram-demo deployment/myapp-frontend -- env | grep NEXT_PUBLIC_API_URL
```

---

## Удаление всех ресурсов

```bash
# Удалить приложение
helm uninstall myapp --namespace telegram-demo
# ИЛИ
kubectl delete -k ./app/k8s/kustomization/overlays/dev

# Удалить инфраструктуру
helm uninstall postgres-infra --namespace telegram-demo
# ИЛИ
kubectl delete -k ./postgres-infra/k8s/kustomization/overlays/dev

# Удалить namespace (это удалит все ресурсы внутри)
kubectl delete namespace telegram-demo
```

---

## Контракт между инфраструктурой и приложением

**Полный контракт**: [postgres-infra/CONTRACT.md](./postgres-infra/CONTRACT.md)

**Ключевые параметры для DEV:**

| Параметр | Значение |
|----------|----------|
| **Host** | `postgres` или `postgres-0.postgres.telegram-demo.svc.cluster.local` |
| **Port** | `5432` |
| **User** | `postgres` |
| **Database** | `support_bot` |
| **Password** | `postgres` (только для DEV!) |
| **DATABASE_URL** | `postgresql://postgres:postgres@postgres:5432/support_bot?sslmode=disable` |

**Ключевые параметры для PROD:**

| Параметр | Значение |
|----------|----------|
| **Host** | `postgres-0.postgres.telegram-prod.svc.cluster.local` |
| **Port** | `5432` |
| **User** | `postgres` |
| **Database** | `support_bot` |
| **Password** | Из переменной окружения или CI/CD |
| **DATABASE_URL** | `postgresql://postgres:SECURE_PASSWORD@postgres-0.postgres.telegram-prod.svc.cluster.local:5432/support_bot?sslmode=disable` |

---
