# Лабораторна робота №3
## Тема: Принципи ISP та DIP

---

## 1. Принцип ISP (Interface Segregation Principle)

Принцип розділення інтерфейсів (ISP) стверджує, що клієнти не повинні залежати 
від методів, які вони не використовують. Краще мати кілька вузьких спеціалізованих 
інтерфейсів, ніж один універсальний.

### Приклад порушення ISP:

```java
interface Worker {
    void work();
    void eat();
}

class Robot implements Worker {
    public void work() { /* працює */ }
    public void eat() { throw new UnsupportedOperationException(); }
}
```

Robot змушений реалізовувати метод eat(), який йому не потрібен — це порушення ISP.

### Вирішення проблеми:

```java
interface Workable {
    void work();
}

interface Eatable {
    void eat();
}

class Robot implements Workable {
    public void work() { /* працює */ }
}

class Human implements Workable, Eatable {
    public void work() { /* працює */ }
    public void eat() { /* їсть */ }
}
```

Тепер кожен клас реалізує лише необхідний інтерфейс.

---

## 2. Принцип DIP (Dependency Inversion Principle)

Принцип інверсії залежностей (DIP) стверджує, що модулі високого рівня 
не повинні залежати від модулів низького рівня — обидва повинні залежати від абстракцій.

### Приклад із застосуванням Dependency Injection:

```java
interface MessageSender {
    void send(String message);
}

class EmailSender implements MessageSender {
    public void send(String message) {
        System.out.println("Email: " + message);
    }
}

class NotificationService {
    private final MessageSender sender;

    public NotificationService(MessageSender sender) {
        this.sender = sender;
    }

    public void notify(String message) {
        sender.send(message);
    }
}
```

### Переваги DIP через DI:

- Зменшення зв'язності між класами
- Легкість заміни реалізацій
- Полегшення модульного тестування (можна передати mock-об'єкт)
- Краща масштабованість та розширюваність системи

---

## 3. Взаємозв'язок ISP, DI та тестування

Вузькі інтерфейси (ISP) роблять залежності мінімальними та чіткими. 
Це полегшує використання Dependency Injection та створення mock-об'єктів 
під час тестування. Поєднання ISP та DIP забезпечує гнучку, 
масштабовану та зручну для тестування архітектуру програмного забезпечення.
