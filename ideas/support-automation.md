# Автоматизация поддержки 📧

> **Набросок, не реализован.** Возможности и метрики ниже описывают замысел, а не готовый воркфлоу.

Система для автоматического парсинга, классификации и маршрутизации запросов поддержки.

## 📝 Описание

Воркфлоу обрабатывает входящие запросы из множественных каналов, классифицирует их по типам, приоритизирует и автоматически маршрутирует нужному агенту. Все события логируются в ClickHouse для аналитики.

## 🎯 Возможности

- **Множественные каналы входа**: Email, Slack, Telegram
- **Классификация**: Bug, Feature Request, Support, Billing
- **Приоритизация**: Urgent (1-2ч), Normal (4ч), Low (24ч)
- **Интеллектуальная маршрутизация**: По типу, навыкам агента, загруженности
- **SLA мониторинг**: Отслеживание времени ответа
- **Логирование в ClickHouse**: Полная история взаимодействий
- **Обновления статуса**: Уведомления заявителю о прогрессе

## 🏗️ Архитектура

```
Email/Slack/Telegram
        ↓
    Webhook
        ↓
   Parse Request
        ↓
  Classify (AI)
        ↓
Prioritize
        ↓
Route to Agent
        ↓
Log to ClickHouse
        ↓
Send Confirmation
```

## 🔧 Требуемые интеграции

- Email (IMAP/SMTP)
- Slack API
- Telegram Bot
- OpenAI (для классификации)
- n8n Database (для агентов и очередей)
- ClickHouse (для логирования)

## 📊 Ожидаемые результаты

| Метрика | Цель |
|---------|------|
| MTTR (Mean Time To Respond) | < 15 мин |
| MTTR (Mean Time To Resolve) | < 4 часов |
| Автоматическая классификация | 95%+ accuracy |
| SLA соблюдение | > 98% |
| Customer satisfaction | > 4.5/5 |

## 📚 Примеры использования

### Сценарий 1: Bug Report
```
User sends email: "App crashes on login"
    ↓
Classified as: Bug (confidence 0.98)
Prioritized as: Urgent
Assigned to: Backend team lead
SLA: 2 hours
Status: 🔴 Open → 🟡 In Progress
```

### Сценарий 2: Feature Request
```
User writes in Slack: "Can we add dark mode?"
    ↓
Classified as: Feature Request (0.92)
Prioritized as: Normal
Assigned to: Product manager
SLA: 24 hours
Status: 🟢 Acknowledged → 💙 Backlog
```

## 🚀 План реализации

- [ ] Настройка Email парсера
- [ ] Интеграция Slack и Telegram
- [ ] OpenAI классификация
- [ ] Логика маршрутизации
- [ ] ClickHouse логирование
- [ ] SLA трекинг
- [ ] Метрики и дашборд
- [ ] Уведомления заявителям

## 💡 Ожидаемые сложности

### Проблема 1: Двусмысленность в классификации
```
Пример: "Payment not working" → Bug или Billing?
Решение: Multi-label classification + confidence threshold
```

### Проблема 2: Перегруженные агенты
```
Пример: Все топ-агенты заняты
Решение: Queue + автоматическое распределение, когда освободятся
```

### Проблема 3: Разные форматы входа
```
Email: структурированный текст
Slack: потоки, упоминания, реакции
Telegram: сообщения, голосовые, фото

Решение: Нормализация в единый формат перед обработкой
```

