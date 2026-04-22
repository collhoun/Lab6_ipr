# Инфраструктура проекта

## Контракт для приложения (DEV окружение)
- **Namespace:** `telegram-demo`
- **Host (FQDN):** `postgres-0.postgres.telegram-demo.svc.cluster.local` (или просто `postgres`, если приложение в том же namespace)
- **Port:** `5432`
- **Secret с доступами:** `postgres-credentials`
  - Ключ логина: `username`
  - Ключ пароля: `postgres-password`
  - Ключ имени БД: `database`   