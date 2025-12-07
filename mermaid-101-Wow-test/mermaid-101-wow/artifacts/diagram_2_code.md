classDiagram
    note "Author: Wow"

    class Person {
        <<abstract>>
        -String name
        -double salary
        -String department
        +getSalary() double
        +getBonus() double
        +Person(name, salary, department)
    }

    class Employee {
        +Employee(name, salary, department)
        +getBonus() double
        +getInfo() String
    }

    class Manager {
        -List~Employee~ subordinates
        +Manager(name, salary, department)
        +getBonus() double
        +addSubordinate(Employee e) void
        +removeSubordinate(Employee e) void
        +getSubordinates() List~Employee~
        +calculateTeamSalary() double
    }

    class Director {
        +Director(name, salary, department)
        +getBonus() double
        +approveBudget() void
        +makeStrategicDecision() void
    }

    Person <|-- Employee
    Person <|-- Manager
    Person <|-- Director
    
    Manager "1" o-- "*" Employee : manages