# CI/CD — проверка изменений, поставка и восстановление

Для обычной поставки используй §1–2 и применимые процедуры из README. При настройке или сбое подключай соответствующие разделы ниже. Поручение задаёт предел действий. Проектные команды и настройки проверяй по действующим scripts, workflows, protections и runbooks.

## 1. Границы CI, CD и окружений

Три штатных профиля GitHub Actions — `CI` (`ci.yml`), `Deploy` (`deploy.yml`) при наличии поставки и `Full regression` (`full-regression.yml`). Сохраняй согласованные проектные исключения.

1. **До push.** Локально выполни минимальный набор тестов по затронутому поведению и рискам. На точном кандидате закрой отдельные REQUIRED до отправки. При отсутствии исполнителя обязательный этап остаётся заблокированным. Подтверждённую ошибку проекта исправь и перепроверь в той же ветке. Для обычного PR не проверяй готовность LocalCI и не запускай его. Общий LocalCI используй только по явному запросу владельца на конкретную полную регрессию или специальную диагностику.
2. **CI в GitHub Actions.** После первого разрешённого push сразу открой PR Ready for review. При открытии и обновлении PR выполняй штатные базовые проверки и тесты затронутого поведения. Сверь фактический SHA кандидата с моделью проекта, включая merge candidate при её применении. Дождись required checks и применимого review. Исправления до merge отправляй в ту же ветку одним push за цикл. Не обходи protections.
3. **`Deploy` после merge.** выполни необходимые проверки `main` по контракту проекта, с подтверждённым reuse по §3, где он применим. При влиянии на runtime или входы поставки поставь точную merge revision или её артефакт в согласованную среду. Подтверди работающую версию, health/readiness и прикладной smoke. Правка документов без такого влияния проходит свой gate без CD.
4. **`Full regression`** — весь применимый поддерживаемый набор только по явному запросу владельца на конкретный прогон. Используй точный SHA назначенной проектом ветки (сейчас `main`). Появление `master` или `development` само по себе не меняет назначенную ветку. Запускай локально при готовом профиле либо вручную в GitHub Actions через `workflow_dispatch`. Сразу после ручного запуска сверь `head_sha` записи GitHub с заказанным SHA. При расхождении останови свой прогон, если он ещё выполняется, и не засчитывай его результат. Если workflow поддерживает `expected_sha`, передай заказанный SHA и проверь `github.sha` до основных проверок. Полная регрессия сама по себе не запускает CD, аудит или пересчёт готовности.

Разделяй PR validation и изменение окружения по triggers, jobs, credentials и permissions. Для сред установи target, назначение и protections. Неизвестный target или недоступный gate оставляет действие открытым. Для переносимых jobs используй Linux по умолчанию. Платформенные проверки запускай на нужной ОС, по возможности отдельной job без несоразмерного setup.

## 2. Validation и merge gates

В первом PR с кодом обеспечь минимальный CI для сборки, статики и поведения по применимости. Валидацию выполняй по единому проектному selector и набору команд из scripts. Сопоставь базу, кандидат, зависимости, версии инструментов и входы. Расхождения и CI-only этапы с причиной покажи в Validation Plan. Не копируй логику тестов в launcher или вторую suite. Отдельную настройку pipeline и CD выполняй в согласованном объёме.

| Что изменилось | Что проверять |
| --- | --- |
| Только документы, включая эталоны | Полный diff подтверждает отсутствие влияния на runtime, сборку и входы выпуска. Проверь документы, ссылки и затронутые контракты, сохрани итоговый required gate. При влиянии на launcher, генерацию или выпуск проверь потребителей. |
| Известное влияние на код или поведение | Базовый PR-профиль и проверки затронутых компонентов и зависимостей. Учитывай AC, критичное общее ядро и риски доступа, денег, миграций и целостности данных. |
| Общие входы, ошибка selector, неполный diff или неизвестное влияние | Расширь выборку до достаточного охвата и запиши причину. Учти config/lockfiles, миграции, test infrastructure и динамические связи. Неизвестный или необъяснимо пустой результат оставь открытым. |

В обычном PR-профиле используй применимые static/build, unit, component, API, DB, integration и browser проверки. Дорогой широкий `affected` запускай отдельно в доступной допущенной среде по конкретному риску или поручению. Если он нужен для приёмки, включи в Validation Plan до push. Для включения дорогого профиля в обычный CI нужны обоснование и отдельное согласование.

Для существенного изменения выбери проверку, которая упадёт при нарушении контракта на реальном стыке. Отдельно проверь отказ или запрещённое действие. Для документации проверяй целостность ссылок, ID и расчётов. Не фиксируй формат заголовка, число AC, наличие старого снимка или архива, если они не являются действующим контрактом. Перенос данных проверяй и на сохранность обязательств.

Определи selection до тяжёлого setup. Поднимай БД, браузеры и другие сервисы только для jobs, которым они нужны. Запускай итоговый required gate и при сбое или отмене зависимых jobs. Учитывай итоги всех применимых jobs и основания skips. Required workflow не должен оставлять статус Pending из-за фильтров ветки, пути или сообщения commit. N/A требует подтверждённой неприменимости, reuse по §3 записывай отдельно. Ошибка selector, недоступность зависимости и незавершённый required job не дают PASS.

Для проектов с CI защити основную ветку от прямого push, force-push и удаления. Требуй PR/MR и обязательный CI на актуальной ревизии (PR head, test merge commit или merge group). Сверь источник check с protections/rulesets. Ограничения платформы и согласованные исключения фиксируй. Для GitHub merge queue используй `merge_group`. Failed required command должна завершаться ошибкой, test discovery — находить ожидаемые tests. Запрещено скрывать обязательные сбои через `continue-on-error`, silent fallback или безусловный success. Self-review не заменяет required approval.

Используй существующие tests. Добавляй проверки существенных непокрытых AC, рисков или регрессий на подходящем уровне. Сохраняй обязательные assertions, browser gates и согласованные исключения. Coverage, mock и configuration сами по себе не доказывают поведение. Для существенного риска учитывай реальный entrypoint, execution model, данные и окружение.

## 3. Время CI и GitHub Actions minutes

Избегай дублей одной suite на `push` и `pull_request`. Отменяй устаревший CI того же PR/workflow через `concurrency` или эквивалент, сохраняя независимые и stateful jobs. Для длительных jobs задавай явные таймауты по фактической длительности и поведению зависаний. Используй безопасные caches по §4. Проверяй частые и дешёвые причины отказа до дорогих шагов, если это выгодно по истории. Не дроби быстрые команды и не сериализуй независимые jobs без пользы. Различай flaky, сбой среды и регрессию. Исправляй причину с сохранением assertions и gates.

**PR → main reuse.** Применяй, если проекту нужно подтверждение на `main` и reuse устраняет подтверждённый повтор. Автоматически подтверди связь слитого PR, проверенных head/base/tested revision и текущего `main`, совпадение Git tree и всех влияющих inputs (dependencies, test/workflow/config и environment). Учти merge commit, squash/rebase или merge queue. Используй trusted repository/workflow и успех всех required jobs последнего релевантного run/attempt этой PR revision. Более новый failed, cancelled, незавершённый или неизвестный результат блокирует reuse. При отличиях, недоступных records или неподтверждённых inputs выполни необходимые проверки `main`. Запиши основание и source run ID. Reuse не заменяет проверку нового артефакта и применимый CD.

Сравнивай сопоставимые runs по времени ожидания, суммарному времени jobs и подтверждённому billing раздельно. Учитывай selection/fallback, setup, tests, build и CD. Бюджет и целевую длительность устанавливай по истории проекта. Стоимость не ослабляет gates. Спекулятивные reruns и длительное наблюдение на GitHub-hosted Actions требуют отдельного согласования и проверки остатка лимита. Ограниченные post-checks и обоснованный retry transient ошибки входят в согласованный scope. Самоизменение workflow или auto-fix push требует отдельной узкой automation с trusted trigger, минимальными правами и защитой от циклов.

### Дополнительные проверки по риску

Специализированные load/stress/soak, large-data, fault и backup/restore выполняй в изоляции по риску и согласованному scope. Для дорогой кампании установи лимиты, критерий остановки и Evidence для воспроизведения сбоя. Playwright добавляй при доказуемой пользе сверх unit/component/API. Штатный режим headless, без debug/watch и автоматического открытия отчёта. Визуальная проверка и воспроизводимые assertions подтверждают разные гарантии.

## 4. Trust boundaries и supply chain

По умолчанию `permissions` read-only/none. Повышай только для нужной job/target. Используй ограниченные short-lived credentials/OIDC, когда это доступно. Передавай reusable workflows только нужные inputs/secrets. Untrusted PR/fork code не получает production secrets, write token, привилегированный persistent runner или внутренние ресурсы. Отделяй deploy runners от PR execution, учитывай изоляцию и очистку self-hosted runners.

`pull_request_target` и привилегированный `workflow_run` не исполняют untrusted PR code и не принимают его artifacts без проверки. PR metadata обрабатывай как данные. Проверяй формат и передавай значения через аргументы или environment вместо вставки в shell source. Фиксируй сторонние Actions и reusable workflows полным commit SHA из проверенного репозитория. Проверяй источники зависимостей, lock integrity и полномочия. Scans, SBOM, signing и attestations — по требованиям и риску.

Изолируй cache по trust context, ОС, runtime и lockfile. Привилегированная job не потребляет cache, доступный на запись недоверенной job. Cache не подтверждает provenance или право на reuse. Не помещай secrets в repository, artifacts, cache и logs.

## 5. Build и identity поставки

Связывай source revision, build run и неизменяемый digest или версию артефакта. При передаче между workflows сверяй repository, происхождение и identity. Production artifact проходит required validation в доверенном контуре. Успех untrusted PR сам по себе не делает его артефакт доверенным. При release build после merge свяжи артефакт с точным merge SHA и применимой validation. По возможности продвигай тот же артефакт. При пересборке проверь новый артефакт и воспроизводимость inputs. CD не зависит от удаляемой feature/fix branch. Публикация — этап согласованной поставки.

### Версии и release notes

Следуй принятой схеме проекта. Свяжи версию с точным SHA/артефактом и сохраняй привязку опубликованного тега. При ведении releases оформляй значимые изменения после applicable delivery Goal, для отдельно поставленного исправления назначь новую версию. Краткие notes составляй по подтверждённому diff между версиями, включая несовместимость и действия при обновлении. Ретроспективные записи — по поручению, с пометкой о восстановлении по истории. Учитывай tag/release triggers, избегай отдельного PR и повторного CI/build/CD ради notes. Release не подтверждает READY или поставку.

## 6. CD и recovery

До изменения среды проверь trusted trigger, repository/ref, exact revision/artifact, target, service, config, полномочия, protections и preconditions. Сериализуй поставки в один target. Непосредственно перед применением проверь, что отложенная job не затрёт более новую версию. Отмена начатой миграции или поставки допустима, если она сохраняет согласованность состояния. Retry требует известной idempotency или безопасной точки продолжения.

До поставки оцени пиковую потребность в месте для копий, временных данных и артефактов. Определи сроки хранения и порядок очистки. После успешной проверки поставки освободи только свои временные ресурсы по согласованной политике. Сохрани необходимые для восстановления данные.

Успех поставки подтверждают работающая версия, readiness и прикладной smoke по проекту. Failed post-check останавливает продвижение. Зафиксируй результат, владельца реакции и согласованное действие восстановления. Для managed платформ проверь account/project, service, bindings и фактическую маршрутизацию. При поэтапной поставке используй предусмотренные сигналы и критерии продолжения, паузы и восстановления. При canary сравни candidate и контроль на сопоставимом трафике в согласованном окне.

### VPS, Docker Compose и IaC по применимости

Проверь SSH host identity, deploy directory, remote/ref/revision, Compose project, допустимые services и persistent volumes. Сохраняй host verification. Git-based deploy использует fast-forward либо exact revision в чистой release directory с сохранением неизвестных изменений. Разделяй доступ CI к VPS и чтение repository/artifact с VPS. Штатная поставка сохраняет volumes и исключает принудительный reset, широкую очистку и system-wide prune. Первичная настройка хоста и перенос данных требуют своего scope.

Для IaC подтверди account/workspace, plan diff, revision, права и влияние на persistent resources. Используй state locking и проектную recovery procedure. Защити state и plan artifacts. Пересоздание или удаление ресурса требует отдельного допуска.

## 7. Runtime configuration и stateful changes

Установи владельца runtime config и secrets. CD сохраняет существующие значения, включая production `.env`. Schema и examples содержат безопасные значения. Отсутствующее обязательное значение блокирует deploy. Проверяй config без раскрытия секретов. Rotation и recovery выполняй в разрешённом scope.

Классифицируй изменения БД, очередей, файловых хранилищ и volumes:
- `NONE` — persistent schema/data сохраняются.
- `BACKWARD_COMPATIBLE_AUTOMATED` — версионированная миграция совместима в окне rollout. Известны locking, длительность, поведение при failure/retry, необходимые backup/recovery preconditions и post-check.
- `EXPLICITLY_GATED` — destructive, несовместимое, необратимое или privileged изменение. До зависимого этапа нужны явные scope/authorization, target, preconditions, recovery/forward-fix и stop criteria. При обязательном backup подтверди пригодность восстановления по принятой процедуре.

По риску изменения определи, нужна ли отдельная копия. При необходимости подготовь её и проверь возможность восстановления по процедуре проекта независимо от плановых бэкапов. После смены идентификатора БД проверь привязки зависимых сервисов и заданий резервирования. Не переназначай их без разрешения.

Открытый stateful gate блокирует свой этап. Auto-rollback допустим при проверенной совместимости artifact/config с уже изменённой schema/state. Откат кода не восстанавливает данные. При отсутствии безопасного rollback применяй согласованный forward-fix или recovery gate. Restore, перенос данных, удаление volumes и широкую очистку выполняй только в разрешённом scope.

## 8. Records и проверка конфигурации

Храни первичные records с проверяемой revision: CI run/check ID и итоги required jobs, build run и identity артефакта, CD run/deployment ID, target, фактически запущенная версия, время, migration result и post-checks. Сохраняй selection/reuse/fallback reason и существенные timings в существующих records. Установи нужные retention/access, исключи secrets. Config подтверждает настройки, выполнение подтверждают records на нужных target и revision.

При настройке локально проверь затронутые trigger/revision/selection/reuse/trust/failure paths и required protections безопасным способом. Сверь неполный diff, changed inputs, отсутствие records и более новый failed run. Фиксируй ограничения. Production и destructive сценарии ради проверки конфигурации не запускай.

## 9. Проектная адаптация и контроль

Используй доступные серверные защиты основной ветки и обязательные проверки. Сопоставь правила с фактическими правами обхода, событиями, условиями jobs и источником статуса. Hooks и локальные настройки используй как дополнительные проверки. Не заявляй о действии правила по одному YAML. Изменяй настройки только в порученном объёме.

Фиксируй в существующих README/runbook команды и условия отдельных обязательных проверок до push, обычного PR-профиля, полной регрессии, условия `main` validation/reuse и поставки. Укажи проектные отличия, основания и применимые среды. Для диагностики и полной регрессии используй отдельные команды или режимы без CD. Отсутствие обязательного профиля GitHub отмечай как пробел. Недоступность LocalCI не блокирует PR. Для `Full regression` укажи назначенную ветку и запуск по явному запросу на конкретный прогон. Специализированные прогоны в расписании требуют отдельного поручения.

При унификации проверь привязки по имени и пути, `workflow_run`, reusable workflows, required checks и защиты ветки. Сохрани необходимые вспомогательные процессы и gates. До снятия старых привязок подтверди работу новых. Запись в Actions без файла на основной ветке сама по себе не доказывает ненужность процесса.

Для новых и обновляемых workflows используй по применимости `DEPLOY_HOST`, `DEPLOY_USER`, `DEPLOY_SSH_KEY`, `DEPLOY_KNOWN_HOSTS`, `DEPLOY_PORT`, `DEPLOY_PATH` для SSH, `API_BASE_URL` для базового URL API и обязательный `expected_sha` для ручной полной регрессии. Разделяй настройки и права разных целей поставки. Имена окружений отражают реальные цели (`production`, `staging`). В README/runbook укажи назначение, область и job-потребителя каждого входа без значений.

Сверяй соответствие по workflows/settings/scripts и первичным records. Эталон обновляй в ближайшем согласованном PR. Если правка только документов запускает лишнюю работу, совмести её с необходимым исправлением workflow. Готовый проверенный PR ради эталона не обновляй. Для сверки используй доступные records и локальные проверки. Отдельные Actions ради документа не запускай. Исключение из safety contract требует решения владельца с правилом, причиной, scope, риском, compensating checks и stop/recovery criteria.

## 10. Профиль LLM Inspector

LLM Inspector поставляется как portable Windows desktop application. Ветка `main` служит источником для разработки и выпуска. Условия финального тега и проверки артефакта описаны в [процедуре выпуска](runbooks/windows-release.md). Серверный CD для проекта имеет статус N/A.

```yaml
profile_version: 1
status: CONFIGURED

architecture_design:
  runtime: Go 1.27.1
  desktop_ui: Wails v2.15.0 + Svelte 5.57.0 / TypeScript 6.0.3; installed WebView2 prerequisite, no automatic download
  package_manager: Go modules with go.sum + npm 12.0.2 ci with package-lock.json; Node 22.23.1
  solution_format: Go module + embedded frontend
  target_rid: win-x64
  runtime_publish: single-file embedded Go runtime/frontend; external installed WebView2 Runtime
  state_store: SQLite WAL, local per-user, single application writer

repository:
  expected_repository: Just9120/llm-inspector
  production_branch: main
  release_branches: []
  release_tag_policy: exact final vMAJOR.MINOR.PATCH reachable from main; prerelease publication disabled

ci:
  workflow: .github/workflows/ci.yml
  events: [pull_request, push:main]
  runner: GitHub-hosted ubuntu-24.04 for selection/docs/policy/gate; windows-2025 x64 for native build/test/smoke
  install_command: go mod download + npm --prefix frontend ci --ignore-scripts --no-audit --no-fund
  lint_command: ./scripts/validate-go.ps1 + npm --prefix frontend run check
  typecheck_command: go vet ./... + npm --prefix frontend run check (after initial binding generation)
  test_command: go test ./... -count=1 -timeout 60s + npm --prefix frontend test
  build_command: ./scripts/build-windows.ps1 + ./eng/release/Test-ReleaseTools.ps1
  workflow_check: CI / windows-go # always-running aggregate; requires selected profile success
  project_required_check: windows-go
  server_protection: NONE_ENFORCED # последняя сверка в локальном состоянии
  lockfile: go.mod/go.sum + frontend/package-lock.json; exact toolchain files .go-version/.node-version/.npm-version
  package_source: Go module proxy/checksum database + registry.npmjs.org locked package integrity
  untrusted_pr_policy: contents:read; no secrets, environments, write token, privileged runner or deploy
  action_pinning: full immutable commit SHA; tag only in comments; enforced by unit policy test
  concurrency: per workflow and PR/ref; stale runs cancel safely
  timeout_minutes: 20
  usage: standard runner in public repository; no billable Actions minutes

full_regression:
  workflow: .github/workflows/full-regression.yml
  event: workflow_dispatch on refs/heads/main on explicit request
  required_input: expected_sha # exact 40-character lowercase commit SHA
  revision_gate: verify main and github.sha before Windows checks
  runner: windows-2025 x64
  publication: disabled

artifacts:
  enabled: false
  type: N/A # publish output stays only in ephemeral CI workspace
  identity: N/A
  registry_or_storage: N/A
  provenance_required: N/A # required if artifact publishing is enabled later

windows_release:
  enabled: true
  workflow: .github/workflows/release.yml
  approved_target: portable unsigned self-contained single-file win-x64 executable
  validated_build_unit: exact hashed self-contained win-x64 publish output
  version_boundary: one main line; product remains v1.0 before publication; first stable tag is v1.0.0, then development advances to v1.1
  trusted_trigger: exact final SemVer tag reachable from main after required validation; prerelease tags fail closed
  signing_identity: N/A # unsigned portable channel; trusted signing belongs to separate Store/MSIX backlog
  distribution_channel: GitHub Releases
  update_channel: manual download # automatic Store updates are deferred
  package_validation: SHA-256 + SBOM + provenance + SmartScreen disclosure + Windows 11 25H2 Home/Pro exact-artifact run
  applicable_evidence: BUILD_PACKAGE_INSTALL # DEPLOY/LIVE remain N/A

deployment:
  cd_enabled: false
  trusted_trigger: N/A
  target_environment: N/A
  target_host_or_account: N/A
  target_directory_or_namespace: N/A
  expected_remote_or_registry: N/A
  expected_branch_tag_or_release: N/A
  environment_protection: N/A
  host_identity_verification: N/A
  deploy_model: N/A
  deploy_command_or_workflow: N/A
  deployment_unit: N/A
  concurrency_group: N/A
  cancel_in_progress_policy: N/A
  health_check: N/A
  live_check: N/A

credentials:
  model: N/A # CD credentials; application/runtime secrets are a separate future design concern
  runtime_config_owner: local user # server CD config N/A
  required_secret_names: N/A # CD secret names only

stateful:
  services: local per-user SQLite WAL in %LOCALAPPDATA%/LLM Inspector/data/inspector.db
  migration_class: forward schema migrations through v5; single application writer
  backup_recovery_contract: startup quick_check plus normal/process-kill committed-history recovery tests; user backup workflow remains deferred

recovery:
  rollback_or_forward_fix: N/A # server deployment recovery
  failed_post_check_action: N/A

metadata_sync:
  enabled: false
  mechanism: N/A
  allowlisted_paths_or_fields: N/A
  loop_protection: N/A
```

### GitHub Actions и обязательные проверки

- [CI](../.github/workflows/ci.yml) выбирает профиль по полному diff на проверенных base и head. Профиль `instructions` применяется к `AGENTS.md` и `docs/ci-cd-rules.md`. Добавление `.github/workflows/ci.yml` выбирает `pipeline` с Go contract tests. Остальные пути, включая README, код и входы сборки, выбирают `windows` с pinned Go/Node/npm, WebView2, сборкой, native smoke и проверкой release package.
- Пустой, неполный или неподтверждённый diff выбирает `windows`. Selector учитывает обе стороны переименования. Итоговый `CI / windows-go` требует успешного preflight и применимых jobs. Пропуск Windows job допустим для `instructions` и `pipeline` при успешных проверках. Неизвестный профиль, сбой или отмена оставляют gate открытым.
- Проверка `windows-go` обязательна перед merge по правилам проекта. Серверные protections/rulesets проверяй отдельно по GitHub. Primary CI/PR records привязывай к фактической ревизии. Открытые обязательства и checkpoint веди в локальном хранилище по [README](../README.md#рабочее-состояние).
- Windows Home/Pro exact-artifact, E12 performance и B02 encrypted two-host LIVE остаются обязательными по [Project Spec](project-spec.md), [Windows validation](runbooks/windows-validation.md) и [secure remote access](runbooks/secure-remote-access.md). Для выпуска нужен exact validated artifact и финальный tag по [release workflow](../.github/workflows/release.yml).
- [Full regression](../.github/workflows/full-regression.yml) запускается вручную по явному запросу на конкретный прогон. Укажи ветку `main` и полный SHA в `expected_sha`. До Windows-проверок workflow сверяет событие, ref и SHA. При подтверждении запуска сопоставь `head_sha` в GitHub с заказанным SHA. Профиль выполняет автоматизированную Go/frontend-регрессию, сборку, нативный smoke и локальные проверки release packaging. Публикация и CD отключены. Ручные release и LIVE gates подтверждаются отдельно.

### Локальная проверка перед push

Для обычного PR выбери минимальный достаточный набор проверок по изменениям и рискам. Зафиксируй отдельные REQUIRED до push. Для инструкций и изменений selector выполни переносимый preflight на точном кандидате. Python 3 и Git нужны из чистого checkout с доступной историей base/head. Подставь проверенный SHA базы. Сводка команды показывает профиль GitHub Actions и результат переносимых проверок.

```powershell
$llmiBase = $env:BASE_SHA
$llmiHead = $env:HEAD_SHA
$llmiOutput = $env:GITHUB_OUTPUT
try {
    $env:BASE_SHA = '<verified-base-sha>'
    $env:HEAD_SHA = (git rev-parse HEAD).Trim()
    if ($LASTEXITCODE -ne 0) { throw 'Cannot resolve candidate HEAD.' }
    $env:GITHUB_OUTPUT = $null
    $workflow = Get-Content -LiteralPath .github/workflows/ci.yml -Raw
    $block = [regex]::Match($workflow, '(?ms)^          # BEGIN LOCAL PREFLIGHT\r?\n(.*?)^          # END LOCAL PREFLIGHT').Groups[1].Value
    if (-not $block) { throw 'Shared preflight block missing.' }
    $script = [regex]::Replace($block, '(?m)^          ', '')
    python -c $script
    if ($LASTEXITCODE -ne 0) { throw 'Preflight failed.' }
}
finally {
    $env:BASE_SHA = $llmiBase
    $env:HEAD_SHA = $llmiHead
    $env:GITHUB_OUTPUT = $llmiOutput
}
```

Выбор `windows` в переносимой сводке задаёт hosted-профиль. Локально запускай команды из [README](../README.md#для-разработки-и-локальной-проверки) только по влиянию изменений и отдельным REQUIRED. Для изменений CI-контракта используй `go test ./internal/domain -count=1 -timeout 60s` с закреплённой версией Go. При изменении входов выпуска проверь [release tooling](../eng/release/Test-ReleaseTools.ps1). Успешный переносимый preflight подтверждает его собственные проверки. Результат hosted job и Windows runtime подтверждай на соответствующих этапах.
