

---

Файл 1: MyGenericSet.java (Сам шаблон)

```java
import java.util.TreeSet;
import java.util.Iterator;

// <T> — это "заглушка" для типа данных (Generic). 
// Вместо T мы потом скажем: "работай с Integer" или "работай со String".
public class MyGenericSet<T> {
    
    // Поле set типа TreeSet. 
    // TreeSet — это коллекция, которая:
    // 1. НЕ ХРАНИТ дубликаты (одинаковые элементы просто не добавятся).
    // 2. АВТОМАТИЧЕСКИ СОРТИРУЕТ элементы (числа по возрастанию, строки по алфавиту).
    // <T> означает, что внутрь мы будем класть элементы того типа, который указали в классе.
    private TreeSet<T> set;

    // Конструктор: создаем пустое дерево, когда пишем new MyGenericSet<>() в Main.
    public MyGenericSet() {
        set = new TreeSet<T>();
    }

    // Конструктор для копирования (нужен для метода объединения).
    // Принимает готовый TreeSet и сохраняет его.
    public MyGenericSet(TreeSet<T> set) {
        this.set = set;
    }

    // Метод ДОБАВЛЕНИЯ. Принимает элемент типа T.
    void add(T item) {
        set.add(item); // Если такой элемент уже есть, TreeSet его проигнорирует.
    }

    // Метод ВЫВОДА на экран.
    void print() {
        System.out.print("Set: ");
        
        // Для прохода по Set мы используем Итератор.
        // В сетах нельзя обратиться по индексу (как в массиве a[i]), поэтому нужен итератор.
        // Iterator<T> — итератор для нашего типа T.
        Iterator<T> it = set.iterator(); 
        
        // hasNext() проверяет: "есть ли еще элементы?"
        while (it.hasNext()) {
            // next() берет текущий элемент и переходит к следующему.
            System.out.print(it.next() + " ");
        }
        System.out.println(); // Перенос строки в конце
    }

    // Метод ОБЪЕДИНЕНИЯ двух множеств (аналог union из ЛР16).
    // Принимает другое множество того же типа (other) и возвращает новое объединенное множество.
    MyGenericSet<T> union(MyGenericSet<T> other) {
        
        // 1. Создаем новое множество res и копируем туда текущее (this.set).
        TreeSet<T> res = new TreeSet<T>(this.set);
        
        // 2. Берем итератор второго множества (other.set).
        Iterator<T> it = other.set.iterator();
        
        // 3. Проходимся по второму множеству...
        while (it.hasNext()) {
            // ...и добавляем каждый его элемент в наш res.
            // TreeSet сам отсортирует всё вместе и выкинет дубликаты!
            res.add(it.next());
        }
        
        // 4. Возвращаем новое объединенное множество.
        return new MyGenericSet<T>(res);
    }
}
```

---

Файл 2: Main.java (Как это использовать)

```java
public class Main {
    public static void main(String[] args) {
        // --- РАБОТА С ЧИСЛАМИ ---
        // Создаем дженерик-сет, подставляя вместо <T> тип <Integer>.
        MyGenericSet<Integer> set1 = new MyGenericSet<>();
        
        set1.add(10);
        set1.add(5);
        set1.add(10); // Дубликат! TreeSet его не добавит.
        
        System.out.println("--- Первое множество (числа) ---");
        set1.print(); // Выведет: 5 10 (отсортировал сам)

        MyGenericSet<Integer> set2 = new MyGenericSet<>();
        set2.add(10);
        set2.add(20);

        System.out.println("--- Второе множество (числа) ---");
        set2.print(); // Выведет: 10 20

        // Объединяем set1 и set2
        MyGenericSet<Integer> unionSet = set1.union(set2);
        System.out.println("--- Объединение ---");
        // Выведет: 5 10 20 (10 не задублировалась, всё отсортировано)
        unionSet.print(); 

        // --- РАБОТА СО СТРОКАМИ ---
        // Тот же самый класс, но теперь вместо <T> подставляем <String>.
        MyGenericSet<String> words = new MyGenericSet<>();
        words.add("Java");
        words.add("Apple");
        words.add("Java"); // Дубликат
        
        System.out.println("\n--- Множество строк ---");
        // Выведет: Apple Java (по алфавиту)
        words.print(); 
    }
}
```

---

