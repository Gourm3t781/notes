Вот чистый код без лишних комментариев, только то, что нужно для работы и защиты.

Файл 1: MyGenericSet.java

```java
import java.util.TreeSet;
import java.util.Iterator;

public class MyGenericSet<T> {
    
    private TreeSet<T> set;

    public MyGenericSet() {
        set = new TreeSet<T>();
    }

    public MyGenericSet(TreeSet<T> set) {
        this.set = set;
    }

    public void add(T item) {
        set.add(item);
    }

    public void print() {
        System.out.print("Set: ");
        Iterator<T> it = set.iterator();
        while (it.hasNext()) {
            System.out.print(it.next() + " ");
        }
        System.out.println();
    }

    public MyGenericSet<T> union(MyGenericSet<T> other) {
        TreeSet<T> res = new TreeSet<T>(this.set);
        Iterator<T> it = other.set.iterator();
        while (it.hasNext()) {
            res.add(it.next());
        }
        return new MyGenericSet<T>(res);
    }
}
```

Файл 2: Main.java

```java
public class Main {
    public static void main(String[] args) {
        
        MyGenericSet<Integer> set1 = new MyGenericSet<>();
        set1.add(10);
        set1.add(5);
        set1.add(10);
        
        System.out.println("--- Первое множество (числа) ---");
        set1.print(); 

        MyGenericSet<Integer> set2 = new MyGenericSet<>();
        set2.add(10);
        set2.add(20);

        System.out.println("--- Второе множество (числа) ---");
        set2.print(); 

        MyGenericSet<Integer> unionSet = set1.union(set2);
        System.out.println("--- Объединение ---");
        unionSet.print(); 

        MyGenericSet<String> words = new MyGenericSet<>();
        words.add("Java");
        words.add("Apple");
        words.add("Java"); 
        
        System.out.println("--- Множество строк ---");
        words.print(); 
    }
}
```

Что это значит в двух словах:

· <T> позволяет использовать один и тот же класс для чисел (Integer) и строк (String).
· TreeSet хранит только уникальные элементы и сразу их сортирует.
· union берет текущий сет, копирует его в новый, добавляет туда элементы второго сета, и TreeSet сам убирает дубликаты.
