
Файл 1: Tovar.java (Сущность и компараторы)

```java
import java.util.Comparator;

public class Tovar {
    // Поля
    private String name;
    private int price;

    // Конструктор
    public Tovar(String name, int price) {
        this.name = name;
        this.price = price;
    }

    // Геттеры
    public String getName() { return name; }
    public int getPrice() { return price; }

    // Вывод на экран
    @Override
    public String toString() {
        return "Name: " + name + " | Price: " + price;
    }

    // ==========================================
    // ВЛОЖЕННЫЕ КЛАССЫ КОМПАРАТОРЫ (Правильно!)
    // ==========================================

    // Сортировка по названию (строки)
    public static class NameComparator implements Comparator<Tovar> {
        @Override
        public int compare(Tovar o1, Tovar o2) {
            return o1.getName().compareToIgnoreCase(o2.getName());
        }
    }

    // Сортировка по цене (числа)
    public static class PriceComparator implements Comparator<Tovar> {
        @Override
        public int compare(Tovar o1, Tovar o2) {
            return Integer.compare(o1.getPrice(), o2.getPrice());
        }
    }
}
```

Файл 2: Magazin.java (Менеджер ArrayList и удаление)

```java
import java.util.ArrayList;

public class Magazin {
    // Наш список
    private ArrayList<Tovar> a = new ArrayList<>();

    // Добавление
    public void add(Tovar t) {
        a.add(t);
    }

    // Вывод
    public void print() {
        System.out.println("--- Spisok tovarov ---");
        for (int i = 0; i < a.size(); i++) {
            System.out.println(a.get(i));
        }
    }

    // ==========================================
    // ШАБЛОН УДАЛЕНИЯ ЧЕРЕЗ p = -1 (Выучить!)
    // ==========================================
    public void del(String name) {
        int p = -1; // -1 значит "не нашли"
        
        for (int i = 0; i < a.size(); i++) {
            // Сравниваем строки через equalsIgnoreCase
            if (a.get(i).getName().equalsIgnoreCase(name)) {
                p = i;  // Запоминаем индекс
                break;  // Выходим из цикла
            }
        }
        
        if (p != -1) {
            a.remove(p); // Удаляем по индексу
            System.out.println("Tovar udalen.");
        } else {
            System.out.println("Tovar ne naiden.");
        }
    }

    // Сортировки
    public void sortByName() {
        a.sort(new Tovar.NameComparator());
    }

    public void sortByPrice() {
        a.sort(new Tovar.PriceComparator());
    }
}
```

Файл 3: Main.java (Ввод и запуск)

```java
import java.util.Scanner;

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);   // для чисел
        Scanner scL = new Scanner(System.in);  // для строк
        Magazin mag = new Magazin();

        System.out.print("Vvedite kol-vo tovarov: ");
        int n = sc.nextInt();

        // Заполнение списка
        for (int i = 0; i < n; i++) {
            System.out.print("Vvedite name: ");
            String name = scL.nextLine();
            
            System.out.print("Vvedite price: ");
            int price = sc.nextInt();
            
            mag.add(new Tovar(name, price));
        }

        // 1. Сортировка по имени
        System.out.println("\n--- Sort po Name ---");
        mag.sortByName();
        mag.print();

        // 2. Сортировка по цене
        System.out.println("\n--- Sort po Price ---");
        mag.sortByPrice();
        mag.print();

        // 3. Удаление
        System.out.print("\nVvedite name dlya udaleniya: ");
        String delName = scL.nextLine();
        mag.del(delName);

        // 4. Проверка после удаления
        System.out.println("\n--- Posle udaleniya ---");
        mag.print();

        sc.close();
        scL.close();
    }
}
```
