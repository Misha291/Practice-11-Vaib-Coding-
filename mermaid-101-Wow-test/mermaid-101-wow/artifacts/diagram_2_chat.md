Представь, что ты системный архитектор. Напиши мне код для Mermaid диаграммы (Система управления персоналом), которая описывает (Класс Person → наследование: Employee, Manager, Director. Атрибуты: name, salary, department. Методы: getSalary(), getBonus(). Связи: Manager имеет список Employees.). Обязательно добавь на схему блок с подписью 'Author: Wow

```mermaid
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
```

**Пояснения к диаграмме:**

1. **Person** - абстрактный базовый класс с общими атрибутами и методами
2. **Employee** - базовый класс сотрудника, переопределяет метод `getBonus()`
3. **Manager** - имеет дополнительный атрибут `subordinates` (список подчиненных) и методы для управления ими
4. **Director** - высший уровень управления с дополнительными методами
5. **Связь агрегации** между Manager и Employee (ромб на стороне Manager):
   - Manager содержит список Employees
   - Сотрудники могут существовать независимо от Manager
6. **Переопределение методов**:
   - Все дочерние классы переопределяют метод `getBonus()` (в реальной системе бонусы рассчитываются по-разному для разных должностей)

Диаграмма отображает:
- Иерархию наследования в системе управления персоналом
- Атрибуты и методы каждого класса
- Отношение "один ко многим" между Manager и Employee
- Конструкторы для инициализации объектов
- Блок с указанием автора