# Карты покрытия

> Документы генерируются. Не правь руками: `python tools/coverage.py`.

Всего в колоде **1362** карт.
Тренажёр: https://tsim0710.github.io/devops-anki/

| домен | jun | mid | sen | всего | подтем | статус |
|---|--:|--:|--:|--:|--:|---|
| [`k8s`](k8s-coverage.md) | 103 | 238 | 101 | **442** | 26 / 26 | закрыт |
| [`networks`](networks-coverage.md) | 54 | 90 | 66 | **210** | 20 / 20 | закрыт |
| [`terraform`](terraform-coverage.md) | 29 | 41 | 28 | **98** | 10 / 10 | закрыт |
| [`gcp`](gcp-coverage.md) | 24 | 46 | 25 | **95** | 8 / 8 | закрыт |
| [`git`](git-coverage.md) | 23 | 42 | 29 | **94** | 9 / 9 | закрыт |
| [`ansible`](ansible-coverage.md) | 28 | 38 | 26 | **92** | 9 / 9 | закрыт |
| [`cicd`](cicd-coverage.md) | 22 | 39 | 30 | **91** | 10 / 10 | закрыт |
| [`aws`](aws-coverage.md) | 16 | 41 | 28 | **85** | 12 / 12 | закрыт |
| [`linux`](linux-coverage.md) | 27 | 29 | 23 | **79** | 13 / 13 | закрыт |
| [`docker`](docker-coverage.md) | 26 | 27 | 23 | **76** | 10 / 10 | закрыт |
| `cloudflare` | — | — | — | — | 0 / 7 | не начат |
| `observability` | — | — | — | — | 0 / 8 | не начат |
| `databases` | — | — | — | — | 0 / 6 | не начат |
| `messaging` | — | — | — | — | 0 / 5 | не начат |
| `vault` | — | — | — | — | 0 / 3 | не начат |
| **итого** | 352 | 631 | 379 | **1362** | | |

---

## Как это устроено

- Цифры и таблицы считаются из `build/manifest.json`.
- Текстовая часть — `plans/notes.yaml`, по разделу на домен.
- Регенерация: `python build.py && python tools/coverage.py`.

Обновлено: 2026-12-24.
