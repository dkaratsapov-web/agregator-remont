# AI_CONTEXT — Agregator Remont («Гарантыч»)

- **Обновлено:** 2026-12-22 (Antigravity)
- **Активная рабочая ветка:** `chore/release-readiness-and-hardening` (база: `main` @ `3fe9d1b`, PR #65)
- **Открытый релизный PR безопасности:** `#66` (`claude/tender-rubin-3h0w2w` @ `0738544`, CI 4/4 зелёный, ждёт слова владельца «вливай»)

## О проекте
Маркетплейс услуг ремонта и строительства (заказчики, подрядчики, администратор; текущая стадия — закрытая бета без приёма и хранения денег).
- **Стек:** pnpm monorepo — `apps/web` (Next.js 16 App Router, React 19, TS, Tailwind 4, PWA), `apps/api` (NestJS 11, Prisma 6, PostgreSQL 16), `packages/shared` (контракты + автогенерируемые типы OpenAPI 3.0), `deploy/` (Docker Compose + Caddy + systemd автодеплой и бэкапы).
- **Ключевые документы:** `README.md`, `docs/CLAUDE_START.md`, `docs/READINESS.md`, `docs/GO_NO_GO.md`, `docs/RELEASE_READINESS_REPORT.md`, `docs/PRODUCT_ROADMAP.md`, `docs/audit/OWNER_VPS_CHECKLIST.md`.

## Команды сборки, проверок и деплоя
- Полный цикл локально: `pnpm lint`, `pnpm typecheck`, `pnpm test`, `pnpm build`, `pnpm openapi:generate` (обязательно после любых правок DTO/контроллеров API).
- Проверки автодеплоя и миграций (работают без Docker): `bash scripts/autodeploy-test.sh`, `bash scripts/migration-check-test.sh`.
- Проверка готовности на VPS (только чтение): `sudo -E bash deploy/autodeploy/readiness.sh`.
- Ограничение локальной среды на текущей машине: установлен `node v22.23.5` и `npm`, но `pnpm` и `docker` не установлены в `PATH`, `node_modules` и `.env` не развёрнуты.

## Текущее состояние и последние изменения
- **2026-12-22 (`chore/release-readiness-and-hardening`):**
  - Проведена живая проверка готовности к выходу (код + GitHub API): статус **NO-GO** (нет ruleset защиты `main`, красный `Lint, typecheck, test, build` на `main@3fe9d1b`, не влит PR #66, не подтверждён VPS и 152-ФЗ).
  - Добавлена проверка прав владельца `$REPO_DIR` (`root`, без `g+w`/`o+w`) в `deploy/autodeploy/install.sh` и пункт `9a` в `docs/audit/OWNER_VPS_CHECKLIST.md`.
  - Подготовлены `docs/RELEASE_READINESS_REPORT.md` (построчный отчёт готовности с оценкой сроков доделки) и `docs/PRODUCT_ROADMAP.md` (дорожная карта по 4 этапам).
- **До этого в `main`:** PR #59 (закрытие P0/P1 аудита 23.10.2026, «Свои данные» 152-ФЗ), PR #61/#64 (поддержка и уведомления об ответах), PR #62 (кэш total каталога), PR #65 (`AUD-10` — блокировка строки пользователя при входе).

## Принятые решения и запреты
- **Не пушить и не мержить в `main` без явного слова владельца («вливай»)** — слияние в `main` запускает автодеплой на VPS.
- **Никаких реальных денег, escrow и обещаний гарантии** до отдельного этапа (Фаза 3, `docs/PAYMENTS_DESIGN.md`).
- **Никаких секретов, токенов, паролей и персональных данных** в репозитории и отчётах.
- **PR #63 (`audit/independent-full-review-2026-10-26`) не сливать** — это материал независимого аудита GPT.
- **Стиль ответов владельцу:** по-русски, просто и конкретно, без выдуманных процентов готовности, без смайликов.

## Незавершённые задачи и следующие шаги
1. Владелец: включить ruleset защиты `main` (`DEV-1`), принять и влить PR #66 (вернёт зелёный CI 4/4 на `main`).
2. Разработка: после PR #66 влить правки этой ветки (`install.sh` + отчёт + дорожная карта) и разобрать Dependabot PR #73.
3. Владелец (VPS + юрист): настроить offsite-бэкапы/уведомления/монитор, пройти `readiness.sh` до `Итог: GO`, закрыть 152-ФЗ (`PRIVACY_OPERATOR`, `/privacy`) и подписать `docs/GO_NO_GO.md`.
