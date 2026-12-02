---
id: TASK-1
title: Publish an engineering case study on orchestrating parallel coding agents
status: In Progress
assignee: []
created_date: '2026-12-02T11:23:24Z'
updated_date: '2026-12-02T14:47:42Z'
labels:
  - ready-for-human
dependencies: []
references:
  - https://github.com/dkoleev/skills
  - https://github.com/dkoleevorg/unity-mobile-game-template
  - https://github.com/mattpocock/skills
  - https://www.aihero.dev/how-to-make-codebases-ai-agents-love
  - https://dkoleev.github.io/
  - >-
    https://github.com/dkoleevorg/unity-mobile-game-template/blob/main/backlog/docs/specifications/doc-3%20-%20On-device-verification-Device-Smoke-Nightly-Extended-and-Runner-Device-Gate.md
type: docs
ordinal: 1000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Подготовить англоязычный инженерный кейс для международных техлидов и нанимающих менеджеров. На примере закрытого Unity-проекта (репозиторий-шаблон `unity-mobile-game-template`) показать авторский вклад в `implement-tasks`: как он связывает инженерные скиллы Мэтта Покока с очередью Backlog.md, параллельной работой агентов в Herdr и проверяемой доставкой PR.

Задача перенесена из `unity-mobile-game-template` (бывшая TASK-14), потому что статья публикуется в этом репозитории. Зависимость TASK-13 (документация интеграции mattpocock/skills и PR-доставки в dkoleev/skills) выполнена в репозитории скиллов.

Сквозной пример — Device Smoke на Android: спецификация `doc-3`, TASK-35, параллельный запуск с TASK-33, PR №32 и GitHub Actions в `unity-mobile-game-template`. Архивные записи Herdr показывают отдельные worktree и выбор правила `High-risk / architectural` для TASK-35 с Codex в роли Worker, Claude в роли Reviewer и глубиной `deep`. Кадр текущего router editor служит иллюстрацией правила. Для исторического запуска использовать согласованные выдержки из архивных записей, PR и CI.

Полная версия на `dkoleev.github.io` служит основной ссылкой для портфолио. Самостоятельная версия для LinkedIn показывает одно инженерное решение на схеме и ведёт к полному разбору. После выхода обеих версий DEV Community можно использовать для кросспоста с `canonical_url` на оригинал.

Связать `grill-with-docs`, `to-spec`, `to-tickets`, `tdd` и `pr` с этапами кейса. Показать, как две оси `code-review` Мэтта Покока вошли в `task-review` и зачем появилась третья ось Correctness. Объяснить, почему задачи с общими Unity-ассетами идут последовательно, когда требуется ручное подтверждение и как ошибка CI возвращается исполнителю.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 На dkoleev.github.io опубликована и добавлена в список статей портфолио полная англоязычная версия. В ней показаны вклад скиллов Мэтта Покока, глубокие модули и TDD, очередь Backlog.md, Git worktree, независимое трёхосевое ревью task-review (Spec, Standards, Correctness), SHIP_PR, проверки GitHub Actions и границы автоматизации. Приведены ссылки на открытые репозитории и команды установки.
- [ ] #2 На примере Device Smoke показана цепочка от спецификации и графа задач до параллельных запусков, PR и CI. Схема, кадр router editor и согласованные выдержки из архивных артефактов доступны читателю без доступа к Unity-репозиторию. Показано, как правило определило назначения Worker и Reviewer и глубину ревью.
- [ ] #3 В LinkedIn опубликована самостоятельная англоязычная статья с одной схемой, разбором одного инженерного решения и ссылкой на полную версию. Статья добавлена в Featured, ссылки на обе версии записаны в TASK-1.
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Before publishing, edit the draft with the edit-article skill (dkoleev/skills): npx skills add dkoleev/skills --skill edit-article, plus its companions no-ai-slop and humanizer (see skills README).

Prepared full English case study, visuals, and LinkedIn draft (pending human review and publishing):
- Blog post: _posts/2026-12-02-orchestrating-parallel-coding-agents.md
- Canonical URL (after push): https://dkoleev.github.io/2026/12/02/orchestrating-parallel-coding-agents.html
- Visuals:
  - assets/images/orchestrating-parallel-coding-agents/workflow-architecture.svg
  - assets/images/orchestrating-parallel-coding-agents/router-editor-high-risk.png
  - assets/images/orchestrating-parallel-coding-agents/linkedin-three-axis-review.png (source: linkedin-three-axis-review.svg)
- LinkedIn draft: backlog/drafts/task-1-linkedin-article.md
- Jekyll config: excluded backlog/, skills-lock.json, and README.md in _config.yml

Remaining human steps:
1. Review the post, visuals, and LinkedIn draft, then push dkoleev.github.io to origin/main.
2. Verify the live article renders on https://dkoleev.github.io/ (index.md lists site.posts automatically).
3. Publish the LinkedIn article with linkedin-three-axis-review.png, pin it to Featured, record both final URLs here, check off AC #1-#3, and move TASK-1 to Done.
<!-- SECTION:NOTES:END -->
