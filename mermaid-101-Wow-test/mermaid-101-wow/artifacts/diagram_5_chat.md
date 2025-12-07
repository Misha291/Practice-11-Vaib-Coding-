Представь, что ты системный архитектор. Напиши мне код для Mermaid диаграммы (E-commerce платформа), которая описывает (Сущности: Customer, Product, Order, OrderItem, Category, Warehouse. Отношения: Customer делает Order, Order содержит OrderItems, OrderItem ссылается на Product, Product принадлежит Category, Product находится на Warehouse.). Обязательно добавь на схему блок с подписью 'Author: Wow

```mermaid
classDiagram
    note "Author: Wow"
    
    class Customer {
        +int id
        +string name
        +string email
        +string address
        +List~Order~ orders
        +placeOrder() Order
        +viewOrderHistory() List~Order~
        +updateProfile() void
    }

    class Order {
        +int id
        +DateTime orderDate
        +string status
        +decimal totalAmount
        +List~OrderItem~ items
        +calculateTotal() decimal
        +processPayment() bool
        +updateStatus() void
    }

    class OrderItem {
        +int id
        +int quantity
        +decimal unitPrice
        +decimal subtotal
        +calculateSubtotal() decimal
    }

    class Product {
        +int id
        +string name
        +string description
        +decimal price
        +int stockQuantity
        +Category category
        +Warehouse warehouse
        +updateStock() void
        +getDetails() string
    }

    class Category {
        +int id
        +string name
        +string description
        +List~Product~ products
        +addProduct() void
        +removeProduct() void
    }

    class Warehouse {
        +int id
        +string name
        +string location
        +List~Product~ products
        +checkStock() int
        +updateInventory() void
    }

    Customer "1" -- "*" Order : places
    Order "1" -- "*" OrderItem : contains
    OrderItem "1" -- "1" Product : references
    Product "1" -- "1" Category : belongs to
    Product "1" -- "1" Warehouse : located in
    Category "1" -- "*" Product : includes
    Warehouse "1" -- "*" Product : stores
```

**Пояснения к диаграмме:**

1. **Основные сущности системы:**
   - **Customer** - покупатель с информацией о профиле и списком заказов
   - **Order** - заказ с датой, статусом, общей суммой и списком позиций
   - **OrderItem** - элемент заказа с количеством, ценой и расчетом подытога
   - **Product** - товар с описанием, ценой, остатком на складе и связями с категорией и складом
   - **Category** - категория товаров с описанием и списком продуктов
   - **Warehouse** - склад с местоположением и списком хранящихся товаров

2. **Отношения между сущностями:**
   - **Customer → Order** (1 ко многим): покупатель может размещать несколько заказов
   - **Order → OrderItem** (1 ко многим): заказ содержит несколько позиций
   - **OrderItem → Product** (1 к 1): позиция заказа ссылается на конкретный товар
   - **Product → Category** (многие к 1): товар принадлежит одной категории
   - **Product → Warehouse** (многие к 1): товар находится на одном складе
   - **Category → Product** (1 ко многим): категория включает много товаров
   - **Warehouse → Product** (1 ко многим): склад хранит много товаров

3. **Ключевые методы:**
   - Управление заказами: расчет суммы, обработка оплаты
   - Управление товарами: обновление остатков, получение деталей
   - Управление складом: проверка наличия, обновление инвентаря
   - Управление категориями: добавление/удаление товаров

4. **Архитектурные особенности:**
   - Четкое разделение ответственности между сущностями
   - Поддержка расширения каталога товаров через категории
   - Учет остатков товаров на складах
   - Полная история заказов для покупателей

**Пример сценария работы:**
1. Покупатель выбирает товары из категории
2. Система проверяет наличие товаров на складе
3. Создается заказ с позициями (OrderItems)
4. Рассчитывается общая сумма заказа
5. После оплаты обновляются остатки на складе