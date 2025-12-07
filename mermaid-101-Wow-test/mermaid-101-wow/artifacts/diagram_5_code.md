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