# Контракт инфраструктуры PostgreSQL

Данный контракт описывает интерфейс подключения приложений к БД PostgreSQL, развёрнутой в этом репозитории инфраструктуры.

## DEV окружение (`telegram-demo`)

| Параметр | Значение |
|----------|----------|
| **Namespace** | `telegram-demo` |
| **Сервис (FQDN)** | `postgres-0.postgres.telegram-demo.svc.cluster.local` или просто `postgres` (если приложение в том же namespace) |
| **Порт** | `5432` |
| **Пользователь БД** | `postgres` |
| **Имя БД** | `support_bot` |
| **Секрет** | `postgres-credentials` |
| **Ключ пароля** | `postgres-password` |

**Пример DATABASE_URL (внутри кластера, в том же namespace):**
```
postgresql://postgres:postgres@postgres:5432/support_bot?sslmode=disable
```

**Пример DATABASE_URL (с FQDN):**
```
postgresql://postgres:postgres@postgres-0.postgres.telegram-demo.svc.cluster.local:5432/support_bot?sslmode=disable
```

---

## PROD окружение (`telegram-prod`)

| Параметр | Значение |
|----------|----------|
| **Namespace** | `telegram-prod` |
| **Сервис (FQDN)** | `postgres-0.postgres.telegram-prod.svc.cluster.local` |
| **Порт** | `5432` |
| **Пользователь БД** | `postgres` |
| **Имя БД** | `support_bot` |
| **Секрет** | `postgres-credentials` |
| **Ключ пароля** | `postgres-password` |
| **Хранилище** | Большой том, проверяемое резервной копией |

**Пример DATABASE_URL:**
```
postgresql://postgres:<PASSWORD>@postgres-0.postgres.telegram-prod.svc.cluster.local:5432/support_bot?sslmode=disable
```

Пароль берётся из секрета `postgres-credentials` (ключ `postgres-password`).

---

## Порядок развёртывания

### 1. Развертывание инфраструктуры (этот каталог)

**Вариант A: Helm**
```bash
# DEV
helm install postgres-infra ./k8s/helm/postgres/ \
  --namespace telegram-demo --create-namespace \
  --values ./k8s/helm/postgres/values-dev.yaml

# PROD
helm install postgres-infra ./k8s/helm/postgres/ \
  --namespace telegram-prod --create-namespace \
  --values ./k8s/helm/postgres/values-prod.yaml
```

**Вариант B: Kustomize**
```bash
# DEV
kubectl apply -k ./k8s/kustomization/overlays/dev

# PROD
kubectl apply -k ./k8s/kustomization/overlays/prod
```

### 2. Проверка готовности

```bash
# Проверить, что Pod postgres-0 готов
kubectl get pods -n telegram-demo
kubectl wait --for=condition=ready pod/postgres-0 -n telegram-demo --timeout=300s
```

### 3. Развертывание приложения

После готовности БД разворачивайте приложение, используя DATABASE_URL из контракта выше.

