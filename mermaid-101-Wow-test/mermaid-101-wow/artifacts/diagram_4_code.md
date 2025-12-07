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