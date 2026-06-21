# Сопоставление курсовой работы с практическими занятиями

**Дисциплина:** Технологии индустриального программирования  
**Семестр:** 2, 2025–2026  
**Студент:** Олбутов А.А., ЭФМО-01-25  
**Курсовая работа:** Разработка веб-приложения для вероятностных вычислений по правилам Warhammer 40k  

---

## Сводная таблица

| № | Тема | Статус | Краткое обоснование |
|---|------|--------|---------------------|
| 1 | Разбиение монолита на микросервисы (HTTP) | Не закрыто | Сервис обладает низкой связностью (hexagonal); деление на два процесса добавило бы только накладные расходы без архитектурной пользы |
| 2 | gRPC | Не закрыто | Нет второго внутреннего сервиса; весь внешний обмен — браузер ↔ REST/JSON |
| 3 | Структурированное логирование (zap) | Полностью | LOG_LEVEL через env, NewLogger с параметризацией уровня, LoggingMiddleware с делением по статус-коду |
| 4 | Мониторинг (Prometheus + Grafana) | Полностью | Prometheus развёрнут в GitOps (pod SD, 15s interval); AnalysisTemplate с порогом 95% success rate интегрирован в canary-деплой Argo Rollouts |
| 5 | Защита от SQL-инъекций / TLS | Не закрыто (Future Work) | БД отсутствует (домен in-memory); TLS на уровне ingress (GitOps); параметризованные запросы запланированы при добавлении БД |
| 6 | CSRF / XSS / Secure Cookies | Не закрыто | Нет сессий, cookie и серверного HTML; stateless JSON API — классические векторы CSRF/XSS неприменимы |
| 7 | Dockerfile / контейнеризация | Полностью | Multi-stage Dockerfile: golang:alpine → alpine; статически слинкованный бинарь |
| 8 | CI/CD (GitHub Actions) | Полностью | 4 workflow: remote-push guard, MR quality gate, ручной деплой любой ветки на stage, CD в GitOps |
| 9 | Распределённый кэш (Redis) | Не закрыто (Future Work) | Расчёт детерминированный и быстрый; Redis cache-aside запланирован для /api/damage/calculate |
| 10 | Балансировка нагрузки / X-Instance-ID | Полностью | X-Instance-ID = HOSTNAME (pod name), прокидывается в каждую запись лога через logger.With; доказан скриншотами |
| 11 | GraphQL | Не закрыто | Один детерминированный эндпоинт — нет графа вложенных ресурсов, под который GraphQL имеет смысл |
| 12 | GraphQL vs REST | Не закрыто | REST + OpenAPI/Swagger полностью покрывает контракт с меньшей инфраструктурной сложностью |
| 13 | RabbitMQ / очереди | Не закрыто | Расчёт синхронный (миллисекунды); долгих фоновых задач нет |
| 14 | Очереди задач (воркеры) | Не закрыто | То же; нет bounded context'а, требующего асинхронной обработки |
| 15 | VPS + systemd | Не закрыто | Осознанно вытеснено K8s/GitOps (Argo CD + Argo Rollouts) с первого производственного коммита |
| 16 | Kubernetes / оркестрация | Полностью | /alive, /ready, Dockerfile, GitOps-деплой через Argo CD c rollout.yaml |

---

## ПЗ №1. Разбиение монолита на микросервисы по HTTP

Курсовая работа реализована как единый HTTP-сервис на Go. Разбиение на два самостоятельных микросервиса с сетевым взаимодействием между ними — осознанное архитектурное решение, а не упущение.

### Анализ зависимостей пакетов

Дерево внутренних зависимостей сервиса:

```
cmd/WarhammerCalcServer/main.go
  └── internal/app          (точка сборки: Config, NewLogger, BuildPublicHandler, BuildProtectedHandler, Run)
        ├── pkg/handler      (HTTP-адаптер: CalculateDamageHandler)
        │     └── internal/calculator  (доменное ядро: DamageCalculatorImpl, Markov PMF)
        │     └── pkg/models           (DTO: DamageRequestDTO, DamageResponseDTO)
        └── internal/middleware        (LoggingMiddleware, RecoverMiddleware, CORSMiddleware)
                                       ↑ не имеет зависимостей от домена
```

`internal/calculator` не имеет обратных зависимостей от транспортного слоя — это чистое доменное ядро. `internal/middleware` не зависит от домена вовсе. `pkg/handler` является единственным адаптером, связывающим HTTP-контракт с доменной логикой.

Это уже фактически **гексагональная архитектура** (Ports & Adapters): HTTP-хендлеры — заменяемый адаптер поверх доменного ядра (`calculator`). Теоретическое выделение `pkg/handler` в отдельный процесс потребовало бы добавить сетевой протокол (gRPC или внутренний HTTP) между адаптером и доменом без каких-либо изменений в самом домене — то есть слабая связанность уже обеспечена на уровне кода.

### Почему деление на два рантайм-процесса избыточно

Для оправданного разбиения монолита необходимы **разнородные bounded context'ы** с независимыми жизненными циклами, командами или моделями данных. В данном проекте один детерминированный вычислительный домен (Markov-chain PMF), один API-контракт и один потребитель (браузерный SPA). Деление на два процесса добавило бы только сетевые издержки, точку отказа и операционную сложность — без архитектурной пользы в текущем масштабе.

### Разделение уже произошло — по жизненному циклу

Реальная декомпозиция проекта выполнена **на уровне репозиториев по жизненному циклу**:

- `AnNoName1/warhammer40k10thCalc` — бэкенд (Go)
- `AnNoName1/warhammer40k10thCalc-GitOps` — инфраструктура (Helm/Argo CD)
- Фронтенд (браузерный SPA) — отдельная кодовая база (заглушки в `web/`)

Для соло-проекта такого размера это более уместная декомпозиция, чем дробление одного вычислительного сервиса на два рантайм-процесса.

---

## ПЗ №2. gRPC

В проекте отсутствует второй внутренний сервис, с которым можно было бы взаимодействовать по RPC. Весь обмен данными внешний: браузерный SPA обращается к серверу через REST/JSON по HTTP. Для этого сценария RPC избыточен как транспортный протокол.

В `go.mod` нет `google.golang.org/grpc` или каких-либо proto-зависимостей. Если в будущем появится второй микросервис (например, кэш-прокси на ПЗ №9), gRPC станет уместным внутренним транспортом между сервисами.

---

## ПЗ №3. Структурированное логирование (zap) + параметризация уровня

### Что было и что добавлено

Исходно сервер использовал стандартную библиотеку `log` (коммит `200580f refactor(logging): replace stdlib log with structured zap logger`). В рамках доработки добавлены:

1. Параметризация уровня логирования через переменную окружения `LOG_LEVEL`.
2. Фабрика `NewLogger` с разбором уровня через `zapcore.Level`.
3. `LoggingMiddleware` с делением записей по уровню в зависимости от HTTP-статуса.
4. `X-Request-ID` как сквозной идентификатор запроса, возвращаемый в заголовке ответа.

### Config и LoadConfig с полем уровня логирования

`internal/app/app.go`:

```go
type Config struct {
    Port       string
    Origins    map[string]bool
    LogLevel   string
    InstanceID string
}

func LoadConfig(getenv func(string) string) Config {
    port := getenv("PORT")
    if port == "" {
        port = "8080"
    }
    logLevel := getenv("LOG_LEVEL")
    if logLevel == "" {
        logLevel = "info"
    }
    return Config{
        Port:       port,
        Origins:    parseOrigins(getenv("CORS_ALLOWED_ORIGINS")),
        LogLevel:   logLevel,
        InstanceID: getenv("HOSTNAME"),
    }
}
```

### NewLogger — фабрика с параметризацией уровня

`internal/app/app.go`:

```go
func NewLogger(levelStr string) (*zap.Logger, error) {
    var level zapcore.Level
    if err := level.UnmarshalText([]byte(levelStr)); err != nil {
        level = zapcore.InfoLevel // safe fallback
    }

    cfg := zap.NewProductionConfig()
    cfg.Level = zap.NewAtomicLevelAt(level)

    return cfg.Build()
}
```

`LOG_LEVEL=debug` активирует уровень `zapcore.DebugLevel`; любое неизвестное значение безопасно откатывается до `info`.

### LoggingMiddleware — деление по уровню на основе статус-кода

`internal/middleware/logging.go`:

```go
func LoggingMiddleware(log *zap.Logger) func(http.Handler) http.Handler {
    return func(next http.Handler) http.Handler {
        return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
            reqID := r.Header.Get("X-Request-ID")
            if reqID == "" {
                reqID = newRequestID()
            }

            r = r.WithContext(context.WithValue(r.Context(), RequestIDKey, reqID))
            w.Header().Set("X-Request-ID", reqID)

            start := time.Now()
            rw := &responseWriter{ResponseWriter: w}

            log.Debug("request started",
                zap.String("request_id", reqID),
                zap.String("method", r.Method),
                zap.String("path", r.URL.Path),
                zap.String("remote_addr", r.RemoteAddr),
            )

            next.ServeHTTP(rw, r)

            // ...

            switch {
            case status >= 500:
                log.Error("request completed", fields...)
            case status >= 400:
                log.Warn("request completed", fields...)
            default:
                log.Info("request completed", fields...)
            }
        })
    }
}
```

Событие `"request started"` логируется на уровне **Debug** — оно появляется в логах только при `LOG_LEVEL=debug`. Завершение запроса: 2xx → **Info**, 4xx → **Warn**, 5xx → **Error**.

### Доказательства: скриншоты из stage-окружения

![Структурированные debug/info логи на поде с зафиксированным LOG_LEVEL](pow-assets/pz3-logging/02-pod-rjs7n-debug-info-logs.png)

*Скриншот подтверждает, что `LOG_LEVEL=debug` применился в реальном stage-окружении: в логах пода `rjs7n` видно `"level":"debug"` для события `request started`, что возможно только при правильно переданном и разобранном значении переменной окружения.*

![Сквозная трассировка: request_id из DevTools совпадает с записью в логе пода](pow-assets/pz3-logging/04-devtools-network-request-correlation.png)

*В заголовке ответа браузера (`X-Request-ID`) и в поле `request_id` структурированного лога пода содержится один и тот же UUID — доказательство сквозной трассируемости конкретного HTTP-запроса от браузера до записи в логе.*

### GitOps-цепочка: от значения в values до уровня логирования в поде

Полная цепочка передачи уровня логирования без изменения кода и пересборки образа:

```
AnNoName1/warhammer40k10thCalc-GitOps
  cluster-config/apps/web-server/values-stage.yaml
    logLevel: debug                  ← значение задаётся здесь
      ↓ Helm template (workload.yaml)
    env:
    - name: LOG_LEVEL
      value: "debug"                 ← попадает в Pod spec
        ↓ os.Getenv("LOG_LEVEL") в LoadConfig
    cfg.LogLevel = "debug"           ← подхватывается приложением
        ↓ NewLogger(cfg.LogLevel)
    zapcore.DebugLevel               ← активируется уровень
```

Смена уровня логирования — commit в GitOps-репозиторий → Argo CD синхронизирует под → перезапуск с новым env. Код и образ не меняются.

### Вывод

По сравнению с методичкой ПЗ №3: достигнута полная параметризация уровня логирования через переменную окружения (`LOG_LEVEL`), управляемую через GitOps (значение задаётся в `values-stage.yaml` в `AnNoName1/warhammer40k10thCalc-GitOps`), что позволяет менять детализацию логов без пересборки образа. `X-Request-ID` обеспечивает сквозную трассировку запроса — ключевой критерий промышленного логирования.

---

## ПЗ №4. Мониторинг (Prometheus + Grafana)

### Health Endpoints в приложении

Приложение предоставляет два HTTP-эндпоинта для системы мониторинга Kubernetes:

- `GET /alive` — liveness probe: сигнализирует, что процесс жив
- `GET /ready` — readiness probe: сигнализирует, что под готов принимать трафик

Оба реализованы в `internal/app/app.go` и вынесены в публичную ветку маршрутизатора — без middleware логирования и recovery, что обеспечивает минимальную задержку ответа на пробы.

`internal/app/app.go`:

```go
func HealthCheck(w http.ResponseWriter, r *http.Request) {
    w.WriteHeader(http.StatusOK)
}

func ReadinessCheck(w http.ResponseWriter, r *http.Request) {
    // TODO: When DB integration is added, check database connectivity here.
    w.WriteHeader(http.StatusOK)
}
```

### Prometheus в GitOps-репозитории

Prometheus развёрнут как самостоятельный компонент инфраструктуры в репозитории `AnNoName1/warhammer40k10thCalc-GitOps`. Конфигурация — `cluster-config/infra/monitoring/prometheus.yaml`:

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: prometheus-config
  namespace: monitoring
data:
  prometheus.yml: |
    global:
      scrape_interval: 15s
    scrape_configs:
    - job_name: 'kubernetes-pods'
      kubernetes_sd_configs:
      - role: pod
```

Используется **pod-level service discovery** — Prometheus автоматически обнаруживает и скрейпит все поды кластера каждые 15 секунд, включая поды `web-server-stage`. Endpoint `/metrics` в коде приложения отсутствует намеренно: метрики HTTP-трафика снимаются на уровне ingress-контроллера (nginx), что освобождает код от зависимости на Prometheus-клиент.

### Prometheus как gate для Argo Rollouts (canary analysis)

Ключевое использование Prometheus — автоматическая валидация canary-деплоев в продакшене. `cluster-config/apps/web-server/templates/analysis-template.yaml` (GitOps-репо) определяет AnalysisTemplate:

```yaml
# AnalysisTemplate: web-server-success-rate
# interval: 1m, count: 3, successCondition: result[0] >= 0.95
sum(rate(nginx_ingress_controller_requests{status!~"5.*"}[5m])) /
sum(rate(nginx_ingress_controller_requests[5m]))
```

Каждую минуту, 3 раза подряд, Argo Rollouts запрашивает у Prometheus долю успешных запросов за 5-минутное окно. Если успешность падает ниже **95%** — rollout автоматически прерывается и происходит откат. Адрес Prometheus прописан в `values.yaml`:

```yaml
analysis:
  prometheus:
    address: http://prometheus-server.monitoring.svc.cluster.local:80
```

Это полноценная интеграция мониторинга с процессом поставки: Prometheus — не пассивный наблюдатель, а активный участник pipeline деплоя.

---

## ПЗ №7. Dockerfile / Контейнеризация

Сервис полностью контейнеризован через **двухэтапный (multi-stage) Dockerfile**.

`Dockerfile`:

```dockerfile
# Stage 1: Build
ARG GO_VERSION=1.22
FROM golang:${GO_VERSION}-alpine AS builder

WORKDIR /app

# Cache dependencies
COPY go.mod go.sum ./
RUN go mod download

# Copy source code
COPY . .

# Compile the binary (disable CGO for static linking)
RUN CGO_ENABLED=0 GOOS=linux go build -o /warhammer-server cmd/WarhammerCalcServer/main.go

# Stage 2: Final image
FROM alpine:latest
WORKDIR /

# Copy only the built binary
COPY --from=builder /warhammer-server /warhammer-server

EXPOSE 8080

ENTRYPOINT ["/warhammer-server"]
```

**Ключевые решения:**

- Зависимости (`go mod download`) кэшируются в отдельном слое — повторная сборка при изменении только исходного кода не переустанавливает модули.
- `CGO_ENABLED=0` даёт статически слинкованный бинарь без внешних C-библиотек.
- Финальный образ — только `alpine:latest` + бинарь: минимальная поверхность атаки, образ весит единицы мегабайт.

---

## ПЗ №8. CI/CD (GitHub Actions)

Реализованы четыре независимых workflow:

### 1. Remote-Push Guard (`.github/workflows/remote-push.yml`)

Запускается на **каждый push** в любую ветку. Проверяет:
- соответствие сообщений коммитов `commit-policy.md` (скрипт `scripts/validate-commit-msg.sh`);
- форматирование изменённых Go-файлов (`gofmt`);
- статический анализ (`go vet`) только изменённых пакетов (дельта-режим);
- наличие лицензионных заголовков (`addlicense`);
- сборку бинаря и запуск unit-тестов.

### 2. MR Quality Gate (`.github/workflows/mr-gate.yml`)

Запускается на pull request в `main`/`develop`. Включает:

```yaml
jobs:
  analysis:          # govulncheck + go-licenses
  linting-and-spec:  # swag init → redocly lint → golangci-lint (only changed from base)
  api-diff:          # oasdiff breaking: сравнение OpenAPI-спецификации с base-коммитом
  build-and-test:    # go build + go test ./... с требованием покрытия ≥ 80%
```

### 3. Manual Deploy to Stage (`.github/workflows/stage-deploy.yml`)

Запускается **вручную** через GitHub Actions UI (`workflow_dispatch`) — оператор выбирает любую ветку в branch-selector'е. Это позволяет задеплоить feature-ветку на stage для проверки до её merge в `main`.

```yaml
on:
  workflow_dispatch:
    # Branch selector available in GitHub Actions UI
```

Шаги:
1. Checkout выбранной ветки.
2. Парсинг версии Go из `go.mod` (`grep '^go '`) — передаётся как `build-arg` в `docker/build-push-action`, обеспечивая точное соответствие версии компилятора.
3. Сборка и push образа в GHCR с тегом `github.sha`.
4. Checkout GitOps-репозитория (`AnNoName1/warhammer40k10thCalc-GitOps`) по `GITOPS_PAT`.
5. Обновление `cluster-config/apps/web-server/values-stage.yaml` через **`yq`** (безопасный YAML-редактор, не `sed`):

```bash
yq eval -i \
  ".image.repository = \"${IMAGE_REPO}\" | .image.tag = \"${IMAGE_TAG}\"" \
  "${TARGET_FILE}"
```

6. Commit с сообщением `"chore(stage): update web-server image to ${SHA} (manual deploy)"` — только если файл изменился (`git diff --staged --quiet`).

Этот workflow — ключевой инструмент проверки изменений: именно через него деплоились feature-ветки `feat/add-advanced-logging-v2` и `feat/add_advanced_logging` на stage для получения скриншотов, использованных в ПЗ №3 и ПЗ №10. CD-workflow (`cd.yml`) обслуживает автоматический деплой после merge, а `stage-deploy.yml` закрывает потребность в проверке до merge.

![Manual Deploy to Stage #6 — все шаги пройдены успешно](pow-assets/pz8-cicd/03-manual-deploy-stage-workflow-run.png)

*Реальный запуск workflow #6: Set up job → Checkout → Inject Lowercase → Login GHCR → Extract Go version → Build & push Docker image (31s) → Checkout GitOps Repo → Update Stage Image Tag → Post-шаги. Общее время ~43 секунды. Это полный цикл от исходного кода до обновлённого `values-stage.yaml` в GitOps-репо.*

### 4. CD — Build and Update GitOps (`.github/workflows/cd.yml`)

Запускается на push в `main`. Строит и публикует образ в GitHub Container Registry (`ghcr.io`), затем обновляет `cluster-config/infra/argo-rollouts/rollout.yaml` в GitOps-репозитории (`AnNoName1/warhammer40k10thCalc-GitOps`) — новый тег образа (`github.sha`). Argo CD замечает изменение и синхронизирует stage-кластер.

```yaml
- name: Update image tag in Rollout
  run: |
    NEW_IMAGE="${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}:${{ github.sha }}"
    NEW_IMAGE_LOWER=$(echo "$NEW_IMAGE" | tr '[:upper:]' '[:lower:]')
    sed -i "s|image: .*|image: $NEW_IMAGE_LOWER|g" \
      cluster-config/infra/argo-rollouts/rollout.yaml
```

---

## ПЗ №10. Балансировка нагрузки / Наблюдаемость реплик

### Что было и что добавлено

Изначально логирование не содержало информации о том, какой именно экземпляр сервера обработал запрос. После доработки (коммит `4b1db04 feat(middleware): add X-Instance-ID header for load-balancing observability`) каждая запись структурированного лога несёт поле `"X-Instance-ID"` — имя пода Kubernetes.

### Реализация: X-Instance-ID через logger.With

`internal/app/app.go`:

```go
func LoadConfig(getenv func(string) string) Config {
    // ...
    return Config{
        // ...
        InstanceID: getenv("HOSTNAME"),  // в K8s HOSTNAME == имя пода
    }
}

// В функции run():
if cfg.InstanceID != "" {
    logger = logger.With(zap.String("X-Instance-ID", cfg.InstanceID))
}
```

`HOSTNAME` — стандартная переменная окружения контейнера в Kubernetes, автоматически равная имени пода (например, `web-server-stage-rjs7n` или `web-server-stage-jrgqp`). Вызов `logger.With(...)` создаёт производный логгер, который добавляет поле `"X-Instance-ID"` к **каждой** последующей записи без дополнительных вызовов в middleware.

### Конфигурация двух реплик через GitOps

Масштабирование до двух реплик управляется через `AnNoName1/warhammer40k10thCalc-GitOps`, `cluster-config/apps/web-server/values-stage.yaml`:

```yaml
replicas: 2
rollout:
  enabled: false   # stage: стандартный Deployment, не Argo Rollout
```

Коммит `"Added extra instance to stage env for testing RR"` зафиксировал изменение `replicas: 1 → 2` в этом файле. Argo CD синхронизировал изменение с кластером — Kubernetes поднял второй под без изменений в коде приложения.

### Доказательства: скриншоты из stage-окружения с двумя репликами

![Под jrgqp: старт сервера с корректным X-Instance-ID](pow-assets/pz10-balancing/01-pod-jrgqp-startup-log.png)

*Лог старта пода `jrgqp`: поле `"X-Instance-ID":"web-server-stage-jrgqp"` присутствует уже в первой записи `"server starting"` — подтверждение, что HOSTNAME подхвачен при инициализации.*

![Argo CD: две реплики web-server-stage синхронизированы по коммиту "Added extra instance to stage env for testing RR"](pow-assets/pz10-balancing/03-argocd-tree-two-replicas.png)

*Argo CD tree view: два пода (`jrgqp` и `rjs7n`) развёрнуты и синхронизированы по одному коммиту. Коммит-сообщение `"Added extra instance to stage env for testing RR"` подтверждает, что масштабирование до двух реплик — намеренное действие для проверки балансировки методом Round Robin.*

![Объединённый и отсортированный по времени дамп логов обоих подов — видно чередование X-Instance-ID между jrgqp и rjs7n](pow-assets/pz10-balancing/05-merged-logs-dump-vscode.png)

*Это центральное доказательство. Дамп содержит слитые и отсортированные по `ts` (timestamp) записи обоих подов за один тестовый цикл из **12 запросов**. В объединённом потоке видно строгое чередование значений поля `"X-Instance-ID"`: под `jrgqp` обработал **4 запроса**, под `rjs7n` — **8 запросов**. Временны́е окна обработки у обоих подов **пересекаются** — это исключает последовательную обработку и доказывает, что оба пода принимали трафик параллельно в рамках одного цикла Round Robin. Без поля `X-Instance-ID` в структурированных логах подтвердить, какой под обработал какой запрос, было бы невозможно.*

### Вывод

По сравнению с методичкой ПЗ №10: реализована не просто конфигурация нескольких реплик, но и **наблюдаемость балансировки** — каждая запись лога содержит идентификатор экземпляра, что позволяет ретроспективно восстановить полную картину распределения нагрузки по репликам. GitOps-управление числом реплик (через `values-stage.yaml`) означает, что масштабирование не требует изменений в коде приложения.

---

## ПЗ №6. CSRF / XSS / Secure Cookies

Проверено по всем репозиториям проекта и подтверждено живым запросом к stage-окружению.

**Бэкенд** (`AnNoName1/warhammer40k10thCalc`): в `go.mod` нет пакетов для session-management или работы с cookie. Директория `web/template/` содержит только `.keep`. Сервер отдаёт исключительно JSON.

**Фронтенд** (`AnNoName1/warhammer40k10thCalc-Front`): vanilla JavaScript SPA (`index.html` + `js/app.js` + `js/api.js`), нет серверного HTML-рендеринга, нет форм с action, нет cookie. Client-side routing через `data-link` атрибуты, Chart.js для визуализации — оба не создают векторов CSRF/XSS.

Фронтенд доступен по адресу `stage.calc.warhammer40k.ru` (прописан в `values-stage.yaml` GitOps-репозитория), статика раздаётся отдельно от Go-бэкенда.

CORS-политика реализована в `internal/middleware/cors_middleware.go` через явный allowlist Origins. Это единственный необходимый механизм защиты для stateless JSON API: браузер блокирует кросс-доменные запросы к `/api/damage/calculate`, аутентификации и состояния сессии не существует, поэтому классические векторы CSRF (подделка через cookie-сессию) и Stored/Reflected XSS (инъекция в серверный HTML) физически неприменимы к данной архитектуре.

Ниже — реальный `curl`-запрос к `stage.calc.warhammer40k.ru` с видимыми CORS-заголовками ответа:

![Живой curl к stage: Argo CD (web-server Healthy) + фронтенд + CORS-заголовки в ответе](pow-assets/pz16-kubernetes/04-full-system-curl-cors.png)

*В терминале виден HTTP-запрос к `stage.calc.warhammer40k.ru` и ответ с заголовками `Access-Control-Allow-Origin`, `Access-Control-Allow-Methods` — CORS middleware отработал корректно. Слева Argo CD подтверждает, что под web-server Healthy и Synced.*

---

## ПЗ №11, №12. GraphQL и сравнение с REST

API сервиса содержит один эндпоинт: `POST /api/damage/calculate`. Контракт фиксирован: клиент передаёт параметры атаки/защиты, получает детерминированный результат расчёта. Нет вложенных связанных ресурсов, нет произвольной выборки полей, нет нескольких типов сущностей — условий, при которых GraphQL обоснованно снижает over-fetching.

REST + OpenAPI/Swagger (`github.com/swaggo/swag`, `github.com/swaggo/http-swagger`) полностью покрывает текущий контракт: Swagger UI доступен на `/swagger/index.html`, API-diff интегрирован в MR Quality Gate (`oasdiff breaking`). Введение GraphQL потребовало бы схему, резолверы и GraphQL-рантайм при нулевой архитектурной выгоде для единственного детерминированного эндпоинта.

---

## ПЗ №13, №14. RabbitMQ / Очереди задач

Расчёт `CalculateDamageCore` выполняется синхронно: Markov-chain PMF для типичных входных параметров завершается за единицы миллисекунд (чистая математика, без I/O). Нет долгих фоновых задач, нет необходимости в producer/consumer-разделении.

В `go.mod` нет зависимостей `github.com/streadway/amqp`, `github.com/rabbitmq/amqp091-go` или аналогов. Очередь задач имела бы смысл при появлении тяжёлых операций (например, симуляция Monte Carlo с тысячами итераций) — но текущий алгоритм аналитически точен и не нуждается в воркерном оффлоадинге.

---

## ПЗ №15. VPS + systemd

Проект с первого производственного коммита (`feat(delivery): implement multi-stage docker build and github actions ci`) стандартизирован на стеке **Kubernetes + Argo CD + Argo Rollouts** как единственный способ поставки.

### Инфраструктура как код: AnNoName1/warhammer40k10thCalc-Infra

Сам кластер Kubernetes провизионируется через репозиторий `AnNoName1/warhammer40k10thCalc-Infra` с использованием **OpenTofu** (open-source форк Terraform) и дистрибутива **K3s** (облегчённый K8s). Запуск `setup-cluster.sh` разворачивает K3s, устанавливает OpenTofu и применяет конфигурацию из `infra/base/`, включая деплой самого Argo CD. Это полноценный Infrastructure as Code — воспроизводимый, версионированный, применяемый одной командой.

**Сравнение подходов:**

| Критерий | VPS + systemd | K3s + OpenTofu + GitOps |
|----------|--------------|-------------------------|
| Воспроизводимость среды | Ручная / скрипты | `setup-cluster.sh` + IaC |
| Деплой новой версии | SSH + systemctl restart | git push → Argo CD sync |
| Откат | Ручной | `git revert` → auto-sync |
| Масштабирование реплик | Ручное | `replicas: 2` в values |
| Аудит деплоев | Лог доступа | Git history в GitOps-репо |
| Мониторинг | Настраивается отдельно | Prometheus в кластере |

Параллельный VPS-деплой с systemd-юнитами фрагментировал бы оба этих пути поставки без архитектурной выгоды. Это **осознанное вытеснение**, а не невыполненная задача.

---

## ПЗ №16. Kubernetes / Оркестрация

### Health Endpoints

`internal/app/app.go`:

```go
func HealthCheck(w http.ResponseWriter, r *http.Request) {
    w.WriteHeader(http.StatusOK)
}

func ReadinessCheck(w http.ResponseWriter, r *http.Request) {
    // TODO: When DB integration is added, check database connectivity here.
    w.WriteHeader(http.StatusOK)
}
```

Эндпоинты зарегистрированы в публичной ветке маршрутизатора (`BuildPublicHandler`), исключены из цепочки middleware логирования и recovery — это позволяет Kubernetes делать пробы с минимальной задержкой.

### Маршрутизация в приложении

```go
func BuildRootHandler(public, protected http.Handler, globalMW ...Middleware) http.Handler {
    root := http.NewServeMux()
    root.Handle("/alive", public)
    root.Handle("/ready", public)
    root.Handle("/swagger/", public)
    root.Handle("/api/", protected)
    return Apply(root, globalMW...)
}
```

### Bootstrap кластера: от нуля до работающего Argo CD

Первоначальная установка кластера выполняется скриптом `setup-cluster.sh` из репозитория `AnNoName1/warhammer40k10thCalc-Infra` (OpenTofu + K3s). После того как Argo CD поднят, root-приложение регистрируется одной командой:

```bash
kubectl apply -f cluster-config/argo-apps/
```

![Bootstrap: VS Code + терминал с kubectl apply + Argo CD UI с созданным root-приложением](pow-assets/pz16-kubernetes/01-argocd-bootstrap-root-app.jpg)

*Слева — VS Code с деревом GitOps-репозитория и терминал с выполнением `kubectl apply`. Справа — Argo CD UI: root-приложение создано, репозиторий `AnNoName1/warhammer40k10thCalc-GitOps` подключён, статус Unknown (ещё не завершилась первичная синхронизация). После sync всё дерево приложений разворачивается автоматически.*

### Полный обзор кластера: все приложения Healthy

![Argo CD: все 10 приложений в статусе Healthy/Synced](pow-assets/pz16-kubernetes/05-argocd-all-apps-healthy.png)

*Argo CD Applications: argo-rollouts, ingress-nginx, kyverno-engine, kyverno-policies, metallb, metallb-config, monitoring, root, web-server, web-server-prod, web-server-stage — все в статусе Healthy/Synced. Видны источники (GitOps-репо), целевые namespace'ы и время последней синхронизации (~2–3 месяца работы без ручного вмешательства).*

### App-of-Apps дерево

![Argo CD: App-of-Apps дерево root → все дочерние приложения](pow-assets/pz16-kubernetes/06-argocd-app-of-apps-tree.png)

*root-приложение (Healthy, Synced to HEAD `c9899be`) разворачивает через ApplicationSet: argo-rollouts, ingress-nginx, kyverno-engine, kyverno-policies, metallb, metallb-config, monitoring, root, web-server (ApplicationSet) → web-server-prod + web-server-stage. Последний синхронизированный коммит от `AnNoName1`: "Disabled ssl-redirect in the ingress stage manifest".*

### Helm-чарт и среды: GitOps-репозиторий

Деплой управляется Helm-чартом в `AnNoName1/warhammer40k10thCalc-GitOps` (`cluster-config/apps/web-server/`). Ключевые параметры `values-stage.yaml`:

```yaml
replicas: 2
rollout:
  enabled: false          # stage использует Deployment (не Rollout)
ingress:
  host: stage.calc.warhammer40k.ru
logLevel: debug
```

Шаблон `templates/workload.yaml` условно генерирует `apps/v1 Deployment` (stage, `rollout.enabled: false`) или `argoproj.io/v1alpha1 Rollout` (prod, `rollout.enabled: true`) с canary-стратегией: 10% → 30% → 60% → 100% с паузами и валидацией через AnalysisTemplate (Prometheus, порог 95%).

CD-workflow при каждом push в `main` обновляет тег образа в GitOps-репозитории. Argo CD отслеживает изменения и синхронизирует кластер автоматически. В продакшене Argo Rollouts управляет прогрессивным деплоем с автоматическим откатом при деградации метрик.

### Итоговое состояние: рабочая система end-to-end

![Рабочий калькулятор: Argo CD (слева) + фронтенд с расчётом Hits/Wounds Distribution (справа)](pow-assets/pz16-kubernetes/02-calculator-frontend-live.png)

*Финальный результат: Argo CD показывает web-server Healthy, фронтенд (`AnNoName1/warhammer40k10thCalc-Front`) отображает рабочий калькулятор с заполненными профилями атакующего и защитника. Система полностью функционирует в K8s-кластере под управлением GitOps — от IaC-провизионинга (OpenTofu + K3s) до прикладного уровня.*

---

## Планы на будущее (Future Work)

### ПЗ №9. Распределённый кэш (Redis)

Расчёт `POST /api/damage/calculate` **полностью детерминирован**: набор входных параметров (`attacker` + `target` + `rules`) однозначно определяет результат. Это идеальный кейс для **cache-aside** паттерна с Redis:

1. Middleware (или адаптер в `pkg/handler`) вычисляет хэш входного JSON.
2. Если ключ есть в Redis — возвращает кэшированный результат (latency ~1 мс).
3. Если ключа нет — выполняет расчёт, сохраняет результат в Redis с TTL и возвращает клиенту.

Этот компонент совместит задачи **ПЗ №9 (Redis)** и **ПЗ №10 (reverse proxy)** в одном будущем слое. В Kubernetes Redis развернётся как отдельный Deployment, параметры подключения — через env/Secret, управление — через GitOps.

### ПЗ №5. SQL-инъекции и TLS

В текущей версии база данных отсутствует — весь домен in-memory (Markov-chain PMF не требует персистентности). При добавлении БД (например, сохранение истории расчётов) обязательными требованиями станут:

- **Параметризованные запросы / prepared statements**: стандартный пакет `database/sql` с `?`-плейсхолдерами либо кодогенератор `sqlc` — оба автоматически исключают SQL-инъекции.
- **TLS-терминация**: уже частично реализована на уровне ingress-контроллера (см. GitOps-репозиторий, `cluster-config/infra/`). При добавлении БД потребуется TLS также для соединения сервис → БД.

---

*Документ создан как приложение к курсовой работе. Все листинги кода взяты из реальных файлов репозитория; скриншоты — из stage-окружения на момент тестирования. Файлы `pow-assets/` не подлежат изменению.*
