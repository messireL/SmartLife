# Issue #259 — первый AI CODE/DOCS workflow проекта (HELD)

Дата: 07.12.2026. **Draft / только исходники / без Production.**

- Проект: `messireL/SmartLife`, GitHub repository ID `1181884651`.
- В `main` нет существующего `.github/workflows` (проверено по GitHub). Ранее не было AI CODE/DOCS caller, который можно безопасно переключить.
- Подготовлен один workflow `.github/workflows/ai-selected-review.yml`: `pull_request_target` только owner-controlled same-repo Ready PR → CODE/DOCS + обязательный независимый Findings, оба `provider_runtime_generation='5'` с общим accepted SHA `2699146a9da9add80f8c91f7880addfd07491f3e`.
- Этот новый workflow **не зарегистрирован** в Actions до размещения на default branch: запрос GitHub workflow identity ID возвращает 404. GitHub repository ID не является workflow ID. Запрещено подменять отсутствующий workflow ID другим или создавать фиктивное одобрение.
- Новая ветка сама по себе не даёт запуск и не активирует CODE/DOCS. Нет новых системных сервисов, SSH, runner, ключей, Compose или изменений server01/02.

## Безопасная последовательность для впервые подключаемого проекта

1. Согласовать способ получения настоящего GitHub workflow ID после безопасной публикации доверенного bootstrap на default branch. Не сливать выбранный workflow вслепую: до owner/root approval job завершится отказом.
2. Зафиксировать точный `ci_workflow_id`, базовый commit SHA, owner actor/bot/policy/targets; отдельно утвердить owner-managed schema5 scope `code/docs`, bound recipient04, root registry и activation pins.
3. Сверить Central/root identities read-only инструментом `scripts/check-ai04-project-coverage.py` из центрального репозитория и подтвердить OIDC/job identity runner04. Ни наличие мониторинга, ни `intent_saved` не означают авторизацию.
4. После отдельно согласованного cutover и merge выполнить **реальные** CODE/DOCS на runner04 с независимым Findings 0C/0S, подписанным `current=true` receipt, ACK, usage, выбранными в UI моделями.
5. Если любой контроль недоступен, сохранять Draft, а не снимать security guards. При сбое после включения восстановить предыдущий default-branch workflow и согласованные root/Central pins по утверждённому rollback.

## Передача в новый чат

Репозиторий: `messireL/SmartLife`, ветка `fix/259-selected-ai-bootstrap-held`; Issue https://github.com/messireL/ai-ci-orchestrator/issues/259. Задача — безопасное первоначальное подключение проекта; доказательства live ещё отсутствуют. Пользовательский релиз не менялся.
