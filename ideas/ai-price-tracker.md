# Парсинг и трансформация данных 📊

> **Набросок, не реализован.** Возможности и метрики ниже описывают замысел, а не готовый воркфлоу.

ETL пайплайн для сбора цен от AI-провайдеров, анализа и визуализации в Metabase.

## 📝 Описание

Воркфлоу регулярно парсит API разных AI-провайдеров (OpenAI, Anthropic, Google, Azure), трансформирует в единый формат, сохраняет историю в ClickHouse и визуализирует в Metabase.

## 🎯 Возможности

- **Парсинг цен**: OpenAI, Anthropic, Google, Azure, Cohere
- **Мониторинг изменений**: Отслеживание изменений цен
- **Трансформация данных**: Нормализация в единый формат
- **История цен**: Сохранение полной истории в ClickHouse
- **Сравнение провайдеров**: Какой дешевле для какой задачи
- **ROI анализ**: Эффективность использования каждого провайдера
- **Аномалия детектирование**: Неожиданные скачки цен
- **Метаbase визуализация**: Красивые графики и диаграммы

## 🏗️ Архитектура

```
OpenAI API
Anthropic API
Google API
Azure API
Cohere API
        ↓
   Parse Prices
        ↓
 Normalize Data
        ↓
Calculate Costs
        ↓
Log to ClickHouse
        ↓
Metabase Dashboard
```

## 🔧 Требуемые интеграции

- OpenAI API (pricing page)
- Anthropic API (pricing)
- Google Cloud API (pricing)
- Azure API (pricing)
- Cohere API (pricing)
- ClickHouse (аналитика)
- Metabase (визуализация)

## 💰 Примеры цен

### OpenAI (Jan 2026)
```json
{
  "provider": "openai",
  "models": [
    {
      "name": "gpt-4-turbo",
      "input_token_cost": 0.01,      // за 1K токенов
      "output_token_cost": 0.03
    },
    {
      "name": "gpt-3.5-turbo",
      "input_token_cost": 0.0005,
      "output_token_cost": 0.0015
    }
  ]
}
```

### Anthropic (Claude)
```json
{
  "provider": "anthropic",
  "models": [
    {
      "name": "claude-3-opus",
      "input_token_cost": 0.015,
      "output_token_cost": 0.075
    },
    {
      "name": "claude-3-sonnet",
      "input_token_cost": 0.003,
      "output_token_cost": 0.015
    }
  ]
}
```

## 📊 Примеры анализов

### 1. Сравнение цен
```
Задача: 1M входящих токенов + 100K выходящих (gpt-4-level)

OpenAI GPT-4-turbo:
  Input:  1M × $0.01/1K = $10
  Output: 100K × $0.03/1K = $3
  Total: $13

Anthropic Claude-3-Opus:
  Input:  1M × $0.015/1K = $15
  Output: 100K × $0.075/1K = $7.50
  Total: $22.50

Winner: OpenAI (39% дешевле)
```

### 2. ROI анализ
```
OpenAI Usage за месяц:
  Total cost: $2,500
  Requests processed: 50,000
  Cost per request: $0.05
  Revenue per request: $0.10
  Profit margin: 100%

Google API Usage:
  Total cost: $3,200
  Requests processed: 50,000
  Cost per request: $0.064
  Profit margin: 56%

Recommendation: Migrating to OpenAI saves $700/month
```

### 3. Тренды
```
Анализ за 6 месяцев:
- GPT-4 цена упала на 15%
- Claude 3 вышла и дешевле GPT-4
- Google API стабильна
- Anthropic растет по популярности
```

## 🚀 План реализации

- [ ] Парсер для OpenAI API
- [ ] Парсер для Anthropic API
- [ ] Парсер для Google API
- [ ] Парсер для Azure API
- [ ] Трансформация в единый формат
- [ ] Сохранение в ClickHouse
- [ ] Расчет ROI для каждого
- [ ] Детектирование аномалий
- [ ] Metabase dashboard
- [ ] Автоматические отчеты

## 📋 ClickHouse схема

```sql
CREATE TABLE ai_provider_prices (
  date Date,
  provider String,          -- openai, anthropic, google
  model_name String,        -- gpt-4-turbo, claude-3
  task_type String,         -- chat, embedding, moderation
  input_token_cost Decimal(10, 8),  -- за 1K токенов
  output_token_cost Decimal(10, 8),
  context_window UInt32,
  max_output_tokens UInt32,
  parsed_at DateTime
) ENGINE = MergeTree()
ORDER BY (date, provider, model_name);

CREATE TABLE usage_logs (
  timestamp DateTime,
  provider String,
  model String,
  input_tokens UInt32,
  output_tokens UInt32,
  cost_usd Decimal(10, 4),
  project String,
  user_id String
) ENGINE = MergeTree()
ORDER BY (timestamp, provider);
```

## 📈 Metabase дашборд идеи

### 1. Таблица сравнения цен
```
Model            | Provider   | Input (1K)  | Output (1K) | Context |
gpt-4-turbo      | OpenAI     | $0.010      | $0.030      | 128K    |
claude-3-opus    | Anthropic  | $0.015      | $0.075      | 200K    |
gemini-1.5       | Google     | $0.0025     | $0.0075     | 2M      |
```

### 2. График тренда цен
```
Y-axis: Цена за 1K токенов
X-axis: Дата
Lines: Каждый провайдер и модель
```

### 3. ROI по проектам
```
Pie chart: Распределение затрат по проектам
Bar chart: Затраты vs Revenue для каждого
```

### 4. Рекомендации
```
"Если мигрировать на Anthropic Claude экономим $X в месяц"
"Gemini API заметно дешевле для embedding задач"
```

## 💡 Ожидаемые сложности

### Проблема 1: Публичные API vs Pricing page
```
Scenario: OpenAI не предоставляет API для цен, только HTML
Solution:
- Парсить HTML страницу и извлекать таблицы
- Или использовать специализированные сервисы (например, langsmith.com)
```

### Проблема 2: Разные единицы измерения
```
OpenAI: за 1K токенов
Google: за миллион токенов
Azure: за 1000 часов вычисления

Solution: 
- Нормализовать в единую единицу в ClickHouse
- Хранить исходные единицы для справки
```

### Проблема 3: Контекст окна и лимиты
```
Scenario: Claude 3 поддерживает 200K контекст, но дороже за большие окна
Solution:
- Добавить context_window в схему
- Анализировать эффективность в зависимости от размера
```

## 🔄 Расписание обновлений

```
Ежедневно:
  - Проверка цен OpenAI и Anthropic
  
Еженедельно:
  - Полное обновление всех провайдеров
  - Расчет трендов и ROI
  - Отправка отчета

Ежемесячно:
  - Аналитический отчет
  - Рекомендации по оптимизации
```

