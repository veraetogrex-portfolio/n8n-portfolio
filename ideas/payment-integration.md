# Интеграция платежных систем 💳

> **Набросок, не реализован.** Возможности и метрики ниже описывают замысел, а не готовый воркфлоу.

Единая платежная система с поддержкой Stripe, PayPal, Yandex.Kassa с синхронизацией статусов и аналитикой.

## 📝 Описание

Воркфлоу управляет полным жизненным циклом платежа: от инициации платежа, обработки webhook'ов, обновления статусов, синхронизации с ClickHouse для аналитики и отправки уведомлений заказчику.

## 🎯 Возможности

- **Множественные платежные системы**: Stripe, PayPal, Yandex.Kassa
- **Обработка Webhook'ов**: Реакция на события платежей в реальном времени
- **Синхронизация статусов**: payment_pending → paid → fulfilled
- **ClickHouse аналитика**: Стоимость, комиссии, конверсия
- **Реконсиляция**: Сравнение источников данных (API vs DB)
- **Уведомления**: Email, SMS, Telegram, Push notifications
- **Refund обработка**: Полные и частичные возвраты
- **Fraud detection**: Детектирование подозрительных платежей

## 🏗️ Архитектура

```
Customer initiates payment
        ↓
Payment Provider (Stripe/PayPal)
        ↓
    Webhook
        ↓
  Parse Payment
        ↓
Update Order Status
        ↓
Log to ClickHouse
        ↓
Send Notification
        ↓
Trigger Fulfillment
```

## 🔧 Требуемые интеграции

- Stripe API
- PayPal API
- Yandex.Kassa API
- ClickHouse (для аналитики)
- Email (для уведомлений)
- SMS (Twilio для SMS)
- Telegram (для уведомлений)
- Firebase (для push-уведомлений)

## 📊 Метрики и KPI

| Метрика | Текущий | Цель |
|---------|---------|------|
| Payment Success Rate | - | > 98% |
| Average Processing Time | - | < 2 сек |
| Fraud Detection Rate | - | < 0.5% |
| Reconciliation Rate | - | 99.9% |
| Webhook Delivery | - | 100% |

## 💰 Платежный цикл

### 1. Инициация
```
1. Customer выбирает товар
2. Система выводит форму оплаты
3. Customer вводит данные карты
4. Отправляем запрос на Stripe/PayPal
```

### 2. Обработка
```
1. Платежный провайдер обрабатывает платеж
2. Отправляет Webhook в наш воркфлоу
3. Мы обновляем статус заказа
4. Сохраняем в ClickHouse
```

### 3. Подтверждение
```
1. Отправляем Email receipt
2. Отправляем SMS уведомление (опционально)
3. Отправляем Telegram сообщение
4. Запускаем процесс fulfillment
```

### 4. Возврат (если нужен)
```
1. Customer запрашивает refund
2. Инициируем refund через платежный провайдер
3. Обновляем статус заказа
4. Отправляем уведомление о возврате
```

## 📋 Пример платежа

```json
{
  "event": "payment.success",
  "data": {
    "payment_id": "py_123456",
    "order_id": "ord_789",
    "amount": 9999,  // в центах
    "currency": "USD",
    "provider": "stripe",
    "customer": {
      "email": "user@example.com",
      "phone": "+1234567890"
    },
    "status": "succeeded",
    "timestamp": "2026-01-15T10:30:00Z",
    "fee": 299,  // комиссия платежного провайдера
    "net_amount": 9700
  }
}
```

## 🚀 План реализации

- [ ] Подключение Stripe API
- [ ] Подключение PayPal API
- [ ] Webhook обработчик для платежей
- [ ] Обновление статусов в БД
- [ ] Логирование в ClickHouse
- [ ] Отправка уведомлений
- [ ] Обработка refund'ов
- [ ] Реконсиляция платежей
- [ ] Dashboard с метриками

## 💡 Ожидаемые сложности

### Проблема 1: Webhook reliability
```
Scenario: Webhook потеряется в пути
Solution: 
- Retry mechanism (exponential backoff)
- Webhook delivery tracking в БД
- Periodic reconciliation проверка
```

### Проблема 2: Race conditions
```
Scenario: Одновременные запросы на один платеж
Solution:
- Использовать idempotency keys (Stripe)
- Транзакции в ClickHouse
- Mutex для критических операций
```

### Проблема 3: Разные валюты и комиссии
```
Scenario: Платеж в EUR через Stripe, но комиссия в USD
Solution:
- Стандартизировать валюту в ClickHouse
- Сохранять исходную валюту
- Конвертировать при анализе
```

## 📊 Аналитика в ClickHouse

```
CREATE TABLE payments (
  payment_id String,
  order_id String,
  amount UInt32,
  currency String,
  provider Enum('stripe', 'paypal', 'yandex'),
  status Enum('pending', 'succeeded', 'failed', 'refunded'),
  fee UInt32,
  net_amount UInt32,
  created_at DateTime,
  completed_at DateTime,
  customer_email String
) ENGINE = MergeTree()
ORDER BY (created_at, provider);
```

### Полезные запросы:

```sql
-- Общий объем платежей по провайдерам
SELECT provider, sum(amount) as total 
FROM payments 
WHERE created_at > today() - 30
GROUP BY provider;

-- Success rate по часам
SELECT toStartOfHour(created_at) as hour,
       countIf(status = 'succeeded') / count() * 100 as success_rate
FROM payments
GROUP BY hour
ORDER BY hour DESC;

-- Средняя комиссия
SELECT provider, avg(fee * 100.0 / amount) as commission_pct
FROM payments
WHERE status = 'succeeded'
GROUP BY provider;
```

