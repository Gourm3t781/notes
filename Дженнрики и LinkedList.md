
🟢 ЗАДАНИЕ 1: Дженерики (Параметризованный массив)

Файл 1: MyArray.java

```java
class MyArray<T extends Comparable<T>> {
    T[] arr;

    MyArray(T[] a) {
        this.arr = a.clone();
    }

    T getByIndex(int i) throws ArrayIndexOutOfBoundsException {
        if (i < 0 || i >= arr.length) {
            throw new ArrayIndexOutOfBoundsException("Vihod za granitsi");
        }
        return arr[i];
    }

    void print() {
        System.out.print("Massiv: ");
        for (int i = 0; i < arr.length; i++) {
            System.out.print(arr[i] + " ");
        }
        System.out.println();
    }

    // Поиск максимума (используем compareTo, так как T - объект)
    int findMaxIndex() {
        int maxIdx = 0;
        for (int i = 1; i < arr.length; i++) {
            if (arr[i].compareTo(arr[maxIdx]) > 0) maxIdx = i;
        }
        return maxIdx;
    }

    int findMinIndex() {
        int minIdx = 0;
        for (int i = 1; i < arr.length; i++) {
            if (arr[i].compareTo(arr[minIdx]) < 0) minIdx = i;
        }
        return minIdx;
    }

    // Разворот массива
    void reverse() {
        for (int i = 0; i < arr.length / 2; i++) {
            T temp = arr[i];
            arr[i] = arr[arr.length - 1 - i];
            arr[arr.length - 1 - i] = temp;
        }
    }

    boolean isSymmetric() {
        for (int i = 0; i < arr.length / 2; i++) {
            if (arr[i].compareTo(arr[arr.length - 1 - i]) != 0) return false;
        }
        return true;
    }
}
```

Файл 2: MainArray.java

```java
import java.util.Scanner;

public class MainArray {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        Scanner scL = new Scanner(System.in);

        System.out.print("Vvedite razmer massiva: ");
        int n = sc.nextInt();
        Integer[] m1 = new Integer[n];

        for (int i = 0; i < n; i++) {
            System.out.print("Element [" + i + "]: ");
            m1[i] = sc.nextInt();
        }

        MyArray<Integer> intArr = new MyArray<>(m1);
        intArr.print();

        try {
            System.out.print("Vvedite indeks dlya poiska: ");
            int searchIdx = sc.nextInt();
            System.out.println("Element [" + searchIdx + "]: " + intArr.getByIndex(searchIdx));
        } catch (ArrayIndexOutOfBoundsException e) {
            System.out.println("Oshibka: " + e.getMessage());
        }

        System.out.println("Max index: " + intArr.findMaxIndex());
        System.out.println("Min index: " + intArr.findMinIndex());
        System.out.println("Simmetrichny? " + intArr.isSymmetric());
        
        intArr.reverse();
        System.out.print("Posle razvorota: ");
        intArr.print();

        sc.close();
        scL.close();
    }
}
```

---

🔵 ЗАДАНИЕ 2: LinkedList (Список вещественных чисел)

Файл 1: MyList.java

```java
import java.util.LinkedList;
import java.util.Iterator;

class MyList {
    LinkedList<Double> list = new LinkedList<>();

    void add(Double d) {
        list.add(d);
    }

    void print() {
        System.out.println("List: " + list);
    }

    // Удаление с конца (descendingIterator идет с конца в начало)
    void delFromEnd(Double value) {
        Iterator<Double> it = list.descendingIterator();
        while (it.hasNext()) {
            if (it.next().equals(value)) {
                it.remove();
                break; 
            }
        }
    }

    double getAveragePositive() {
        double sum = 0;
        int count = 0;
        for (Double d : list) {
            if (d > 0) {
                sum += d;
                count++;
            }
        }
        if (count == 0) return 0;
        return sum / count;
    }

    Double getByIndex(int i) {
        return list.get(i);
    }

    // Разворот через добавление в начало
    void reverse() {
        LinkedList<Double> rev = new LinkedList<>();
        for (Double d : list) {
            rev.addFirst(d);
        }
        list = rev;
    }

    boolean isSymmetric() {
        for (int i = 0; i < list.size() / 2; i++) {
            if (!list.get(i).equals(list.get(list.size() - 1 - i))) {
                return false;
            }
        }
        return true;
    }
}
```

Файл 2: MainList.java

```java
import java.util.Scanner;
import java.util.Locale;

public class MainList {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        
        // Включаем точку для ввода дробных чисел (3.5 вместо 3,5)
        sc.useLocale(Locale.US);

        System.out.print("Vvedite kol-vo elementov spiska: ");
        int n = sc.nextInt();

        MyList myList = new MyList();
        
        for (int i = 0; i < n; i++) {
            System.out.print("Element " + (i + 1) + ": ");
            double d = sc.nextDouble();
            myList.add(d);
        }

        myList.print();
        System.out.println("Srednee polozhitelnyh: " + myList.getAveragePositive());
        System.out.println("Simmetrichny? " + myList.isSymmetric());

        System.out.print("Vvedite znachenie dlya udaleniya s konca: ");
        double delVal = sc.nextDouble();
        myList.delFromEnd(delVal);
        
        System.out.println("Posle udaleniya: ");
        myList.print();

        sc.close();
    }
}
```
