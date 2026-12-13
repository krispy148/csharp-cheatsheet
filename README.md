# Шпаргалка з C#: 20 екзаменаційних білетів

> Приклади розраховані на **.NET 8 або новіший**.

## Зміст

[1](#білет-1) · [2](#білет-2) · [3](#білет-3) · [4](#білет-4) · [5](#білет-5) · [6](#білет-6) · [7](#білет-7) · [8](#білет-8) · [9](#білет-9) · [10](#білет-10) · [11](#білет-11) · [12](#білет-12) · [13](#білет-13) · [14](#білет-14) · [15](#білет-15) · [16](#білет-16) · [17](#білет-17) · [18](#білет-18) · [19](#білет-19) · [20](#білет-20)

---

## Білет 1

**1. Які методи має `System.Object`?**
`ToString()`, `Equals()`, `GetHashCode()`, `GetType()`, `ReferenceEquals()`, `MemberwiseClone()`, `Finalize()`.

**2. Навіщо потрібні generics?**
Один код для різних типів, перевірка типів під час компіляції, без boxing.

**3. `PersonViewModel` з `INotifyPropertyChanged`**

> **Проєкт:** 🪟 WPF (сам клас працює і в консолі)  
> **Куди вставити:** новий файл `PersonViewModel.cs`

```csharp
using System.ComponentModel;
using System.Runtime.CompilerServices;

public class PersonViewModel : INotifyPropertyChanged
{
    private string _name = "";
    private int _age;
    public string Name { get => _name; set { _name = value; Notify(); } }
    public int Age { get => _age; set { _age = value; Notify(); } }

    public event PropertyChangedEventHandler? PropertyChanged;
    private void Notify([CallerMemberName] string? p = null) =>
        PropertyChanged?.Invoke(this, new PropertyChangedEventArgs(p));
}
```

---

## Білет 2

**1. Яку проблему вирішує наслідування?**
Дублювання коду: спільний код пишуть один раз у базовому класі.

**2. Для чого бібліотека Bogus?**
Генерує фейкові дані для тестів і наповнення БД.

**3. `ObservableCollection` + `DataGrid`**

> **Проєкт:** 🪟 WPF

📄 **`MainViewModel.cs`** (новий файл; замість `WpfApp` впишіть назву свого проєкту)

```csharp
using System.Collections.ObjectModel;
using System.Windows.Input;

namespace WpfApp;

public record Person(string Name, int Age);

public class RelayCommand(Action run) : ICommand
{
    public event EventHandler? CanExecuteChanged { add { } remove { } }
    public bool CanExecute(object? p) => true;
    public void Execute(object? p) => run();
}

public class MainViewModel
{
    public ObservableCollection<Person> People { get; } = new();
    public ICommand AddCommand { get; }
    public MainViewModel() =>
        AddCommand = new RelayCommand(() => People.Add(new Person("Іван", 20)));
}
```

📄 **`MainWindow.xaml`** (вставте всередину `<Window>` замість `<Grid>`; у тегу `<Window>` має бути `xmlns:local="clr-namespace:WpfApp"`)

```xml
<Window.DataContext><local:MainViewModel/></Window.DataContext>
<StackPanel>
    <DataGrid ItemsSource="{Binding People}" IsReadOnly="True"/>
    <Button Content="Додати" Command="{Binding AddCommand}"/>
</StackPanel>
```

---

## Білет 3

**1. Що означає `sealed`?**
Забороняє наслідувати клас або далі перевизначати метод.

**2. Для чого конструктор копіювання?**
Створює новий об'єкт із даними наявного.

**3. `BankAccount` з валідацією**

> **Проєкт:** 🖥️ Консоль або 🪟 WPF (це лише клас, виклик треба додати)  
> **Куди вставити:** `BankAccount.cs` (WPF) або в кінець `Program.cs` (консоль)

```csharp
public class BankAccount
{
    private decimal _balance;
    public decimal Balance
    {
        get => _balance;
        set
        {
            if (value < 0) throw new ArgumentException("Баланс не може бути від'ємним");
            _balance = value;
        }
    }
}
```

---

## Білет 4

**1. Що означає `static`?**
Член належить класу, а не об'єкту.

**2. Що таке Class Library?**
Проєкт (DLL) з кодом для використання в інших програмах.

**3. `List<Shape>` і `GetArea()`**

> **Проєкт:** 🖥️ Консоль  
> **Куди вставити:** `Program.cs` (замініть увесь вміст)

```csharp
List<Shape> shapes = new() { new Circle(2), new Square(3) };
foreach (var s in shapes) Console.WriteLine(s.GetArea());

abstract class Shape { public abstract double GetArea(); }
class Circle(double r) : Shape { public override double GetArea() => Math.PI * r * r; }
class Square(double a) : Shape { public override double GetArea() => a * a; }
```

---

## Білет 5

**1. Для чого `base`?**
Звернення до конструктора або членів батьківського класу.

**2. Чим `struct` відрізняється від `class`?**
`struct` є значущим типом і копіюється за значенням. `class` є посилальним типом і копіює посилання. Структура не наслідує інші класи чи структури.

**3. Читання файлу в `List<string>`**

> **Проєкт:** 🖥️ Консоль (це лише метод, виклик треба додати)  
> **Куди вставити:** `Program.cs` (додайте в кінець файлу)

```csharp
static List<string> ReadLines(string path)
{
    try { return File.ReadAllLines(path).ToList(); }
    catch (FileNotFoundException)
    {
        Console.WriteLine("Файл не знайдено");
        return new List<string>();
    }
}
```

---

## Білет 6

**1. Стандартні винятки .NET**
`ArgumentException`, `ArgumentNullException`, `NullReferenceException`, `IndexOutOfRangeException`, `InvalidOperationException`, `FormatException`, `DivideByZeroException`, `FileNotFoundException`.

**2. Для чого `partial`?**
Ділить клас на кілька файлів, наприклад `MainWindow.xaml.cs` і згенерований код.

**3. Методи `Person`**

> **Проєкт:** 🖥️ Консоль  
> **Куди вставити:** `Program.cs` (замініть увесь вміст)

```csharp
var a = new Person("Іван");
var b = new Person("Іван");
Console.WriteLine(a.ToString());                       // Іван
Console.WriteLine(a.Equals(b));                        // True
Console.WriteLine(a.GetHashCode() == b.GetHashCode()); // True
Console.WriteLine(a.GetType().Name);                   // Person

class Person(string name)
{
    public string Name { get; } = name;
    public override string ToString() => Name;
    public override bool Equals(object? o) => o is Person p && p.Name == Name;
    public override int GetHashCode() => Name.GetHashCode();
}
```

---

## Білет 7

**1. Стандартні винятки .NET**
`ArgumentException`, `NullReferenceException`, `FormatException`, `OverflowException`, `InvalidCastException`, `IOException`, `KeyNotFoundException`.

**2. Що таке `INotifyPropertyChanged`?**
Інтерфейс, який повідомляє UI про зміну властивості.

**3. Generic-клас `Box<T>`**

> **Проєкт:** 🖥️ Консоль  
> **Куди вставити:** `Program.cs` (замініть увесь вміст)

```csharp
Console.WriteLine(new Box<int>(5).Value);
Console.WriteLine(new Box<string>("Привіт").Value);
Console.WriteLine(new Box<DateTime>(DateTime.Now).Value);

class Box<T>(T value) { public T Value { get; set; } = value; }
```

---

## Білет 8

**1. Що таке XAML і чим відрізняється від C#?**
XAML є мовою розмітки для опису інтерфейсу, C# є мовою програмування для логіки.

**2. Як оновлюється таблиця в MVVM?**
`ObservableCollection<T>` для додавання й видалення, `INotifyPropertyChanged` для зміни властивостей, прив'язка `ItemsSource`.

**3. Поліморфізм: `Animal`, `Dog`, `Cat`**

> **Проєкт:** 🖥️ Консоль  
> **Куди вставити:** `Program.cs` (замініть увесь вміст)

```csharp
Animal[] animals = { new Dog { Name = "Рекс" }, new Cat { Name = "Мурка" } };
foreach (var a in animals) a.Speak();

class Animal { public string Name = ""; public virtual void Speak() { } }
class Dog : Animal { public override void Speak() => Console.WriteLine($"{Name}: Гав"); }
class Cat : Animal { public override void Speak() => Console.WriteLine($"{Name}: Мяу"); }
```

---

## Білет 9

**1. Що таке generic class?**
Клас із параметром типу, наприклад `List<T>`.

**2. Модифікатори доступу**
`public`, `private`, `protected`, `internal`, `protected internal`, `private protected`, `file`.

**3. `partial class User`**

> **Проєкт:** 🖥️ Консоль або 🪟 WPF (це лише клас, виклик треба додати)

📄 **`User.Fields.cs`** (новий файл)

```csharp
public partial class User
{
    private string _name = "Іван";
}
```

📄 **`User.Methods.cs`** (новий файл)

```csharp
public partial class User
{
    public void Print() => Console.WriteLine(_name);
}
```

---

## Білет 10

**1. Що таке властивість?**
Член класу з `get`/`set` для контрольованого доступу до даних.

**2. Як передати дані між формами?**
Через конструктор, властивість, метод або подію: `new Form2(textBox1.Text).Show();`

**3. Обробка винятків**

> **Проєкт:** 🖥️ Консоль  
> **Куди вставити:** `Program.cs` (замініть увесь вміст)

```csharp
try
{
    int n = int.Parse(Console.ReadLine()!);
    Console.WriteLine(100 / n);
}
catch (DivideByZeroException) { Console.WriteLine("Ділення на нуль"); }
catch (FormatException) { Console.WriteLine("Це не число"); }
finally { Console.WriteLine("Спроба виконана"); }
```

---

## Білет 11

**1. Що таке поліморфізм?**
Один виклик працює по-різному залежно від типу об'єкта.

**2. Що таке конструктор?**
Спеціальний метод, що ініціалізує об'єкт під час створення.

**3. Копіювання структури та класу**

> **Проєкт:** 🖥️ Консоль  
> **Куди вставити:** `Program.cs` (замініть увесь вміст)

```csharp
var s1 = new PointStruct { X = 1 }; var s2 = s1; s2.X = 9;
var c1 = new PointClass { X = 1 };  var c2 = c1; c2.X = 9;
Console.WriteLine($"{s1.X} {c1.X}"); // 1 9

struct PointStruct { public int X; }
class PointClass { public int X; }
```

---

## Білет 12

**1. Для чого `is` та `as`?**
`is` перевіряє тип. `as` безпечно приводить тип і повертає `null` у разі невдачі.

**2. Що таке MVVM?**
Model (дані), View (інтерфейс), ViewModel (логіка й прив'язка).

**3. Виклик `base()`**

> **Проєкт:** 🖥️ Консоль  
> **Куди вставити:** `Program.cs` (замініть увесь вміст)

```csharp
var s = new Student("Іван", "21-КН");
Console.WriteLine($"{s.Name}, {s.Group}");

class Person(string name) { public string Name { get; } = name; }
class Student : Person
{
    public string Group { get; }
    public Student(string name, string group) : base(name) => Group = group;
}
```

---

## Білет 13

**1. `ArrayList` і `List<T>`**
`ArrayList` зберігає `object` і потребує приведення типів. `List<T>` типобезпечний і швидший для значущих типів.

**2. Що таке інкапсуляція?**
Об'єднання даних і методів та обмеження прямого доступу.

**3. Бібліотека `MathLibrary`**

> **Проєкт:** 📚 Class Library + 🖥️ Консоль

📄 **`MathLibrary` → `Calculator.cs`**

```csharp
namespace MathLibrary;
public class Calculator
{
    public int Add(int a, int b) => a + b;
    public int Multiply(int a, int b) => a * b;
}
```

📄 **Консольний проєкт → `Program.cs`** (замініть увесь вміст)

```csharp
using MathLibrary;
var c = new Calculator();
Console.WriteLine(c.Add(2, 3));
Console.WriteLine(c.Multiply(2, 3));
```

Підключення: **Dependencies → Add Project Reference → MathLibrary**.

---

## Білет 14

**1. Для чого `try-catch`?**
Перехоплює й обробляє помилки, щоб програма не завершилась аварійно.

**2. Поле і властивість**
Поле зберігає дані. Властивість керує доступом до них через `get`/`set`.

**3. Статичний лічильник `Counter`**

> **Проєкт:** 🖥️ Консоль  
> **Куди вставити:** `Program.cs` (замініть увесь вміст)

```csharp
for (int i = 0; i < 5; i++) new Counter();
Console.WriteLine(Counter.Count); // 5

class Counter
{
    public static int Count { get; private set; }
    public Counter() => Count++;
}
```

---

## Білет 15

**1. Для чого `ObservableCollection`?**
Повідомляє UI про зміни в колекції.

**2. Які дані генерує Bogus?**
Імена, адреси, email, телефони, дати, числа, компанії, товари, тексти.

**3. Конструктор копіювання `Student`**

> **Проєкт:** 🖥️ Консоль  
> **Куди вставити:** `Program.cs` (замініть увесь вміст)

```csharp
var a = new Student { Name = "Іван", Grades = { 10, 11 } };
var b = new Student(a);

class Student
{
    public string Name = "";
    public List<int> Grades = new();
    public Student() { }
    public Student(Student o)
    {
        Name = o.Name;
        Grades = new List<int>(o.Grades); // окрема копія списку
    }
}
```

---

## Білет 16

**1. Параметри за замовчуванням**
Значення, яке береться, якщо аргумент не передано: `Car(string color = "білий")`.

**2. Для чого `DockPanel`?**
Притискає елементи до країв: `Top`, `Bottom`, `Left`, `Right`.

**3. `sealed class Car`**

> **Проєкт:** 🖥️ Консоль  
> **Куди вставити:** `Program.cs` (додайте в кінець файлу)

```csharp
class Vehicle { }
sealed class Car : Vehicle { }
class SportsCar : Car { } // помилка CS0509: Car є sealed
```

---

## Білет 17

**1. `Window` і `Page`**
`Window` є окремим вікном. `Page` є сторінкою з навігацією, яку показують у `Frame` або `NavigationWindow`.

**2. Що таке наслідування?**
Похідний клас отримує члени базового.

**3. Абстрактний клас `Employee`**

> **Проєкт:** 🖥️ Консоль  
> **Куди вставити:** `Program.cs` (замініть увесь вміст)

```csharp
List<Employee> list = new()
{
    new HourlyEmployee(160, 200),
    new FixedSalaryEmployee(30000)
};
foreach (var e in list) Console.WriteLine(e.CalculateSalary());

abstract class Employee { public abstract decimal CalculateSalary(); }
class HourlyEmployee(int hours, decimal rate) : Employee
{
    public override decimal CalculateSalary() => hours * rate;
}
class FixedSalaryEmployee(decimal salary) : Employee
{
    public override decimal CalculateSalary() => salary;
}
```

---

## Білет 18

**1. Для чого `finally`?**
Виконується після `try` незалежно від того, чи був виняток; тут звільняють ресурси.

**2. Конструктор чи властивість?**
Конструктор кращий для обов'язкових даних, властивість для необов'язкових або змінних.

**3. Приведення через `as` і власний виняток**

> **Проєкт:** 🖥️ Консоль (метод і виняток, виклик треба додати)  
> **Куди вставити:** `Program.cs` (додайте в кінець файлу)

```csharp
static int ToInt(object value)
{
    int? result = value as int?;
    return result ?? throw new InvalidTypeException("Значення не є int");
}

class InvalidTypeException(string message) : Exception(message);
```

---

## Білет 19

**1. Що таке приховування даних?**
Закриття внутрішнього стану через `private`.

**2. Що таке колекція?**
Об'єкт для зберігання групи елементів: `List`, `Dictionary`, `Queue`, `Stack`.

**3. Клас `Session`**

> **Проєкт:** 🖥️ Консоль  
> **Куди вставити:** `Program.cs` (замініть увесь вміст)

```csharp
new Session(); new Session(); new Session();
Console.WriteLine(Session.Count); // 3

class Session
{
    public static int Count;
    public Session() => Count++;
}
```

---

## Білет 20

**1. Що таке абстрактний клас?**
Не можна створити його об'єкт; може містити абстрактні та звичайні методи.

**2. Способи читання файлів**
`File.ReadAllText`, `File.ReadAllLines`, `File.ReadLines`, `StreamReader`, `FileStream`.

**3. Тварини, `sealed` і поліморфізм**

> **Проєкт:** 🖥️ Консоль  
> **Куди вставити:** `Program.cs` (замініть увесь вміст)

```csharp
List<Animal> animals = new() { new Dog(), new Cat() };
foreach (var a in animals) a.Speak();

class Animal { public virtual void Speak() => Console.WriteLine("..."); }
sealed class Dog : Animal { public override void Speak() => Console.WriteLine("Гав"); }
class Cat : Animal { public override void Speak() => Console.WriteLine("Мяу"); }

// class RobotDog : Dog { }  // помилка CS0509: Dog є sealed
```
