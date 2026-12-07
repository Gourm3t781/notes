
---

Золотые правила для контрольной (выучи наизусть)

1. Дженерик (<T>) — это просто "заглушка" для типа данных. Вместо T может быть Integer, String или даже твой собственный класс. Пишется в треугольных скобках.
2. Set — это коллекция, где нет повторяющихся элементов.
3. TreeSet — это Set, который автоматически сортирует элементы (числа по возрастанию, строки по алфавиту).
4. HashSet — это Set, который не сортирует элементы (выводит в случайном порядке), но работает быстрее.

---

Шаблон: Обобщенный класс с TreeSet

Допустим, задание: "Описать обобщенный класс MyCollection<T>, который хранит уникальные элементы в отсортированном виде. Реализовать добавление, удаление и вывод".

Разделим на 2 файла.

Файл 1: MyCollection.java (Дженерик + Set)

```java
import java.util.TreeSet;
import java.util.Iterator;

// Буква T в скобках означает, что класс обобщенный (Generic)
public class MyCollection<T> {
    // Внутри храним TreeSet (он отсортирует и уберет дубликаты)
    private TreeSet<T> set;

    public MyCollection() {
        set = new TreeSet<T>();
    }

    // Добавление элемента
    public void add(T item) {
        set.add(item); // TreeSet сам проверит на дубликат
    }

    // Удаление элемента
    public void del(T item) {
        set.remove(item);
    }

    // Вывод на экран через итератор (как любят преподы)
    public void print() {
        System.out.print("Элементы: ");
        Iterator<T> it = set.iterator();
        while (it.hasNext()) {
            System.out.print(it.next() + " ");
        }
        System.out.println();
    }
    
    // Проверка на пустоту
    public boolean isEmpty() {
        return set.isEmpty();
    }
}
```

Файл 2: Main.java (Демонстрация работы)

```java
public class Main {
    public static void main(String[] args) {
        // 1. Работа с числами (Integer)
        MyCollection<Integer> numbers = new MyCollection<>();
        numbers.add(5);
        numbers.add(2);
        numbers.add(5); // Дубликат не добавится!
        numbers.add(8);
        
        System.out.println("--- Числа ---");
        numbers.print(); // Выведет: 2 5 8 (TreeSet отсортировал сам!)

        // 2. Работа со строками (String)
        MyCollection<String> words = new MyCollection<>();
        words.add("Java");
        words.add("Apple");
        words.add("Java"); // Дубликат не добавится!
        
        System.out.println("\n--- Строки ---");
        words.print(); // Выведет: Apple Java (по алфавиту)
        
        // 3. Удаление
        words.del("Java");
        System.out.println("\nПосле удаления Java:");
        words.print();
    }
}
```

---

Если попадется задание на чистом Set (без дженериков)

Если завтра дадут просто: "Создать множество чисел, найти сумму/пересечение/объединение", используй этот шаблон:

```java
import java.util.TreeSet;
import java.util.Iterator;

public class Main {
    public static void main(String[] args) {
        // Создаем множество целых чисел
        TreeSet<Integer> mySet = new TreeSet<>();
        
        // Добавляем (дубликаты игнорируются)
        mySet.add(10);
        mySet.add(5);
        mySet.add(10); // Проигнорируется
        
        // Печать через цикл for-each (самый простой способ, если препод разрешает)
        System.out.println("Множество: " + mySet); 
        
        // Проверка на наличие
        if (mySet.contains(5)) {
            System.out.println("5 есть в множестве");
        }
        
        // Итератор (классика)
        Iterator<Integer> it = mySet.iterator();
        while (it.hasNext()) {
            Integer x = it.next();
            // тут можно что-то сделать с x
        }
    }
}
```

---
