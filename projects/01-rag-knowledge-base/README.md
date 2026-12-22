# RAG: база знаний из Google Docs

Раз в час проверяет документ. Если он изменился, пересобирает индекс в Pinecone. Это часть RAG, которая готовит данные; поиска и чат-бота здесь нет.

```mermaid
flowchart LR
  A[Google Drive Trigger] --> B[Get a document] --> C[Clean text] --> D[Split into chunks]
  D --> E[Create embeddings] --> F[Merge]
  D --> F
  F --> G[Build vectors] --> H[Clear index] --> I[Upsert vectors]
```

| Шаг | Что происходит |
|---|---|
| Clean text | Убирает кавычки, скобки, эмодзи, управляющие символы и лишние пробелы. На пустом документе останавливает запуск |
| Split into chunks | Режет текст по 500 слов, добавляет номер чанка и ID документа |
| Create embeddings | `text-embedding-3-small` через AIML API, один запрос на чанк |
| Clear index | Удаляет старые векторы. Стоит после эмбеддингов: если они не получились, старый индекс остаётся на месте |
| Upsert vectors | Записывает векторы вместе с исходным текстом |

## Настройка

- **Credentials:** Google Drive OAuth2, Google Docs OAuth2, Pinecone API. Для AIML API нужен Header Auth: имя `Authorization`, значение `Bearer <ключ>`.
- **Заменить в нодах:** `YOUR_GOOGLE_DOC_ID` (два места) и `YOUR_INDEX_HOST` (два места).
- **Индекс Pinecone:** размерность 1536.

## Ограничения

- Один документ на индекс: перед записью индекс очищается целиком, а ID чанков (`chunk_0`, `chunk_1`…) не содержат ID документа.
- Чанки не перекрываются, поэтому мысль на границе может разорваться.
- Все векторы уходят одним запросом. Для большого документа понадобятся пачки.
