Представь, что ты системный архитектор. Напиши мне код для Mermaid диаграммы (Система уведомлений), которая описывает (Интерфейс Notifier (send()) → реализация: EmailNotifier, SMSNotifier, PushNotifier. Класс NotificationService использует Notifier.). Обязательно добавь на схему блок с подписью 'Author: Wow

```mermaid
classDiagram
    note "Author: Wow"
    
    class NotificationService {
        -Notifier notifier
        +NotificationService(Notifier notifier)
        +sendNotification(string message, string recipient) void
        +setNotifier(Notifier notifier) void
        +broadcastNotification(string message, list recipients) void
    }

    class Notifier {
        <<interface>>
        +send(string message, string recipient) void
    }

    class EmailNotifier {
        -string smtpServer
        -int port
        +EmailNotifier(smtpServer, port)
        +send(string message, string recipient) void
        +attachFile(string filePath) void
    }

    class SMSNotifier {
        -string apiKey
        -string senderId
        +SMSNotifier(apiKey, senderId)
        +send(string message, string recipient) void
        +checkBalance() double
    }

    class PushNotifier {
        -string firebaseToken
        -string appId
        +PushNotifier(firebaseToken, appId)
        +send(string message, string recipient) void
        +sendToTopic(string message, string topic) void
    }

    NotificationService ..> Notifier : uses
    Notifier <|.. EmailNotifier : implements
    Notifier <|.. SMSNotifier : implements
    Notifier <|.. PushNotifier : implements
```

**Пояснения к диаграмме:**

1. **Интерфейс Notifier:**
   - Определяет общий контракт `send()` для всех типов уведомлений
   - Позволяет легко добавлять новые типы уведомлений

2. **Конкретные реализации:**
   - **EmailNotifier** - отправка email, дополнительные методы для вложений
   - **SMSNotifier** - отправка SMS, методы для проверки баланса
   - **PushNotifier** - push-уведомления, поддержка отправки по темам

3. **NotificationService:**
   - Использует интерфейс Notifier (зависимость через конструктор)
   - Может динамически менять способ отправки уведомлений
   - Содержит бизнес-логику отправки уведомлений
   - Поддерживает массовую рассылку

4. **Типы связей:**
   - `..>` - зависимость (NotificationService зависит от интерфейса Notifier)
   - `<|..` - реализация интерфейса

5. **Принципы проектирования:**
   - Принцип инверсии зависимостей (DIP) - зависимость от абстракций
   - Стратегия (Strategy) - выбор алгоритма отправки уведомлений
   - Легко тестируется через моки/стабы

**Пример использования:**
```java
Notifier notifier = new EmailNotifier("smtp.example.com", 587);
NotificationService service = new NotificationService(notifier);
service.sendNotification("Ваш заказ готов", "user@example.com");
```

Диаграмма показывает гибкую систему уведомлений, соответствующую принципам SOLID.