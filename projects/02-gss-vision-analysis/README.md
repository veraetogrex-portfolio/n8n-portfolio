# GSS: анализ рендеров недвижимости

Сделано как тестовое задание, исходная версия лежит в [testovoe-zadanie](https://github.com/veraetogrex-portfolio/testovoe-zadanie). Здесь два воркфлоу с общей базой в Supabase.

## GSS-01: классификация

Принимает ссылку на изображение, определяет тип кадра и теги, сохраняет результат.

```mermaid
flowchart LR
  A[Webhook] --> B[Check Duplicate] --> C{Уже есть?}
  C -- да --> X[Стоп]
  C -- нет --> D[Создать job] --> E[PROCESSING] --> F[Gemini через OpenRouter] --> G[Разбор JSON]
  G -- успех --> H[Сохранить] --> I[CLASSIFIED]
  G -- ошибка --> J[Сохранить ошибку] --> K[FAILED]
```

- Объект с тем же `property_id` повторно не обрабатывается, если прошлая попытка не закончилась `FAILED`.
- Таймаут модели 60 секунд. Ошибка или ответ без JSON не роняют воркфлоу, а записываются в базу.

![Схема GSS-01 в n8n](screenshots/gss01-workflow.png)

## GSS-02: повторы

Получает вердикт контроля качества и решает, что делать дальше.

```mermaid
flowchart LR
  A[Webhook] --> B[Последняя попытка] --> C[Новые параметры] --> D{Действие}
  D -- RETRY --> E[Перегенерация] --> F[Сохранить попытку] --> G[GENERATING]
  D -- FATAL_ERROR --> H[MANUAL_REVIEW] --> I[Сохранить] --> J[Slack]
  D -- SUCCESS --> K[COMPLETED] --> L[Сохранить]
```

![Схема GSS-02 в n8n](screenshots/gss02-workflow.png)

Повторов не больше трёх, четвёртый `FAIL` уходит на ручную проверку. Параметр меняется по подсказке контроля качества:

| `suggested_fix` | Что меняется |
|---|---|
| `increase_structure_strength` | `structure_scale` +0,10, не больше 1,0 |
| `smooth_geometry` | `structure_scale` −0,05, не меньше 0,2 |
| `increase_detail` | `cfg_scale` +0,5, не больше 15 |
| `reduce_artifacts` | `cfg_scale` −0,5, не меньше 3 |

## Настройка

1. Выполни [`schema.sql`](schema.sql) в SQL Editor Supabase: таблицы `jobs`, `renders`, `generation_attempts` и четыре view для мониторинга.
2. Импортируй [`gss01-vision.json`](workflows/gss01-vision.json) и [`gss02-retry-logic.json`](workflows/gss02-retry-logic.json).
3. Создай credentials: Supabase (URL и service role key) и два Header Auth, для OpenRouter и Nano Banana. Имя `Authorization`, значение `Bearer <ключ>`.
4. Нода Slack выключена. Нужны алерты — подключи свой Slack и включи её.

## Проверка

```bash
curl -X POST https://YOUR_N8N/webhook/gss01-vision \
  -H "Content-Type: application/json" \
  -d '{"property_id": "550e8400-e29b-41d4-a716-446655440000", "image_url": "https://example.com/render.jpg"}'

curl -X POST https://YOUR_N8N/webhook/gss02-qc-result \
  -H "Content-Type: application/json" \
  -d '{"job_id": "<id из jobs>", "render_id": "<id из renders>", "qc_result": {"verdict": "FAIL", "reason": "Geometry distortion", "suggested_fix": "increase_structure_strength"}}'
```
