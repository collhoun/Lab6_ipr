#  Быстрый старт

Пошаговое руководство для развертывания инфраструктуры и приложения локально.

## Требования

-  Кластер Kubernetes запущен (`kubectl cluster-info` работает)
-  Установлены: `kubectl`, `helm` (опционально для Helm-варианта)
-  StorageClass доступен: `kubectl get storageclass`
-  Docker установлен и работает (`docker --version`)

##  Подготовка: Сборка Docker образов

Для локальной разработки нужно предварительно собрать Docker образы приложения через Docker Compose:

```bash
cd examples/telegram-support-bot
docker-compose build
```

**Важно:**
- Образы должны быть доступны в локальном Docker или Docker Desktop
- Для Minikube выполните перед сборкой: `eval $(minikube docker-env)`
- Для Kind (если используете Kind кластер) загрузите образы в кластер после сборки:

```bash
# Определите имя кластера (по умолчанию 'kind' или 'desktop')
kind get clusters

# Загрузите образы
kind load docker-image telegram-support-bot-backend:latest --name <cluster-name>
kind load docker-image telegram-support-bot-frontend:latest --name <cluster-name>
```

##  Вариант 1: Быстрое развертывание с Helm (рекомендуется для prod)

### Шаг 1: Создание namespace

```bash
kubectl create namespace telegram-demo
```

### Шаг 2: Развертывание PostgreSQL

```bash
cd mylab

helm install postgres-infra ./postgres-infra/k8s/helm/postgres/ \
  --namespace telegram-demo \
  --values ./postgres-infra/k8s/helm/postgres/values-dev.yaml
```

Проверка:
```bash
kubectl get pods -n telegram-demo
# postgres-0   1/1     Running   0          XXs
```

Ожидание готовности (30-60 сек):
```bash
kubectl wait --for=condition=ready pod/postgres-0 -n telegram-demo --timeout=300s
```

### Шаг 3: Развертывание приложения

```bash
helm install myapp ./app/k8s/helm/myapp/ \
  --namespace telegram-demo \
  --values ./app/k8s/helm/myapp/values-dev.yaml
```

Проверка:
```bash
kubectl get pods -n telegram-demo
```

### Шаг 4: Проверка health-checks 

**Backend:**
```bash
# Терминал 1
kubectl port-forward -n telegram-demo svc/myapp-backend 8080:8080

# Терминал 2
curl http://localhost:8080/health
```

**Frontend:**
```bash
# Терминал 1
kubectl port-forward -n telegram-demo svc/myapp-frontend 3000:3000

# Браузер
http://localhost:3000
```

---

##  Вариант 2: Развертывание с Kustomize (рекомендуется для dev)

### Шаг 1: Развертывание PostgreSQL

```bash
cd mylab

kubectl apply -k ./postgres-infra/k8s/kustomization/overlays/dev
```

Проверка:
```bash
kubectl get pods -n telegram-demo
kubectl wait --for=condition=ready pod/postgres-0 -n telegram-demo --timeout=300s
```

### Шаг 2: Развертывание приложения

```bash
kubectl apply -k ./app/k8s/kustomization/overlays/dev
```

Проверка:
```bash
kubectl get pods -n telegram-demo
```

### Шаг 3: Health-checks

Как в Варианте 1, Шаг 4

---

##  Автоматическое развертывание (скрипт)

Для полностью автоматического развертывания используйте скрипт:

```bash
# DEV + Helm
bash deploy.sh telegram-demo dev helm

# DEV + Kustomize
bash deploy.sh telegram-demo dev kustomize

# PROD + Helm
bash deploy.sh telegram-prod prod helm
```

---

##  Проверка контракта БД

Убедитесь, что приложение может подключиться к БД:

```bash
# Через exec в контейнер приложения
kubectl exec -it -n telegram-demo deployment/myapp-backend -- \
  sh -c 'echo "Проверка DATABASE_URL:" && echo $DATABASE_URL'

# Прямое подключение к БД
kubectl exec -it -n telegram-demo pod/postgres-0 -- \
  psql -U postgres -d support_bot -c "SELECT 1;"
```

---

##  Удаление (Helm)

```bash
helm uninstall myapp --namespace telegram-demo
helm uninstall postgres-infra --namespace telegram-demo
kubectl delete namespace telegram-demo
```

##  Удаление (Kustomize)

```bash
kubectl delete -k ./app/k8s/kustomization/overlays/dev
kubectl delete -k ./postgres-infra/k8s/kustomization/overlays/dev
kubectl delete namespace telegram-demo
```

---

##  Решение проблем

###  Pod postgres-0 зависает в статусе Pending

```bash
# Проверить events
kubectl describe pod postgres-0 -n telegram-demo

# Возможные причины:
# - Нет StorageClass: kubectl get storageclass
# - Нет ресурсов в кластере: kubectl top nodes
```

###  Backend не может подключиться к БД

```bash
# Проверить переменную окружения
kubectl exec -it deployment/myapp-backend -n telegram-demo -- sh
$ env | grep DATABASE_URL

# Проверить сеть между podами
kubectl exec -it pod/postgres-0 -n telegram-demo -- nc -zv postgres 5432
```

###  Port-forward не работает

```bash
# Проверить, запущен ли Service
kubectl get svc -n telegram-demo

# Проверить, правильные ли имена сервисов
# Должны быть: myapp-backend, myapp-frontend, postgres
```

---

##  Дополнительная информация

- [Полная документация](./README.md)
- [Контракт инфраструктуры](./postgres-infra/CONTRACT.md)
- [Документация приложения](./app/README.md)

