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