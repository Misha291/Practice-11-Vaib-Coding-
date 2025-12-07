Представь, что ты системный архитектор. Напиши мне код для Mermaid диаграммы (E-commerce система (Товары и Заказы)), которая описывает (Классы: Product (id, name, price), Order (id, date, total), Customer (id, email), Cart (items: List). Ассоциации и композиции между ними.). Обязательно добавь на схему блок с подписью 'Author: Wow

```mermaid
classDiagram
    note "Author: Wow"
    
    class Product {
        -int id
        -string name
        -decimal price
        +getInfo() string
        +getPrice() decimal
        +updatePrice(decimal newPrice) void
    }

    class Cart {
        -List~Product~ items
        +addItem(Product p) void
        +removeItem(Product p) void
        +getItems() List~Product~
        +calculateTotal() decimal
        +clearCart() void
    }

    class Customer {
        -int id
        -string email
        -string name
        -string address
        +placeOrder(Cart cart) Order
        +getOrderHistory() List~Order~
        +updateProfile(string name, string address) void
    }

    class Order {
        -int id
        -DateTime date
        -decimal total
        -OrderStatus status
        +calculateTotal() decimal
        +processPayment() void
        +updateStatus(OrderStatus newStatus) void
        +getOrderDetails() string
    }

    class OrderItem {
        -int quantity
        -decimal unitPrice
        +calculateSubtotal() decimal
    }

    Cart "1" *-- "*" Product : contains
    Customer "1" -- "*" Order : places
    Order "1" *-- "*" OrderItem : includes
    OrderItem "1" -- "1" Product : refers to
    Customer "1" -- "1" Cart : has
```

**Пояснения к диаграмме:**

1. **Основные классы системы:**
   - **Product** - товар с базовыми атрибутами и методами управления
   - **Cart** - корзина покупок, содержит список товаров
   - **Customer** - покупатель, который размещает заказы
   - **Order** - заказ с информацией о дате, общей стоимости и статусе

2. **Дополнительный класс:**
   - **OrderItem** - элемент заказа, связывающий товар с заказом, хранит количество и цену на момент покупки

3. **Типы связей между классами:**
   - **Композиция (закрашенный ромб):**
     - Cart *-- Product: корзина полностью владеет товарами в контексте сессии
     - Order *-- OrderItem: заказ владеет элементами заказа
   - **Ассоциация (простая линия):**
     - Customer -- Order: покупатель размещает заказы
     - OrderItem -- Product: элемент заказа ссылается на товар
     - Customer -- Cart: покупатель имеет корзину

4. **Ключевые моменты архитектуры:**
   - Cart и Order имеют методы для расчета общей стоимости
   - OrderItem отделяет цену в заказе от текущей цены товара
   - Customer управляет профилем и историей заказов
   - Поддержка статусов заказа (OrderStatus - enum)

Диаграмма представляет типичную структуру E-commerce системы с правильным разделением ответственности между классами.