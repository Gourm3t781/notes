
---

🔴 OpenMP (Потоки)

Шаблон 1. Сумма элементов (Reduction)

Самый надежный вариант, когда каждый поток прибавляет к общей переменной.

```cpp
#include <iostream>
#include <omp.h>
using namespace std;

int main() {
    int N = 1000;
    double s = 0; // общая сумма
    
    omp_set_num_threads(4); // задаем кол-во нитей
    
    // reduction(+:s) создает локальную копию s для каждого потока
    #pragma omp parallel for reduction(+:s)
    for (int i = 1; i <= N; i++) {
        s = s + i; // каждый поток считает свою часть
    }
    
    cout << "Сумма = " << s << endl;
    return 0;
}
```

Шаблон 2. Интеграл (Метод Симпсона)

Если в задаче просят посчитать интеграл.

```cpp
#include <iostream>
#include <omp.h>
using namespace std;

double f(double x) {
    return x * x; // подынтегральная функция
}

int main() {
    double a = 0.0, b = 1.0;
    int N = 1000000; // N должно быть четным
    double h = (b - a) / N;
    double s = 0;
    
    omp_set_num_threads(4);
    
    #pragma omp parallel for reduction(+:s) schedule(static)
    for (int i = 1; i < N; i++) {
        double x = a + i * h;
        if (i % 2 == 1) s += 4 * f(x); // нечетные
        else            s += 2 * f(x); // четные
    }
    s = s + f(a) + f(b); // крайние точки
    double result = s * h / 3;
    
    cout << "Result = " << result << endl;
    return 0;
}
```

Шаблон 3. Вместо reduction (Critical)

Если препод просит показать, как работает синхронизация.

```cpp
#include <iostream>
#include <omp.h>
using namespace std;

int main() {
    int N = 1000;
    double s = 0;
    
    #pragma omp parallel for
    for (int i = 1; i <= N; i++) {
        #pragma omp critical // блокирует доступ другим потокам
        {
            s = s + i; 
        }
    }
    cout << "Сумма = " << s << endl;
    return 0;
}
```

---

🔵 MPI (Процессы)

Шаблон 1. Сумма массива (Блочный подход + Send/Recv)

Классический вариант, который часто требуют на зачете (как в Лабе №9).

```cpp
#include <iostream>
#include "mpi.h"
using namespace std;

int main(int argc, char** argv) {
    int rank, world_size, N = 100;
    double ProcSum = 0.0, TotalSum = 0.0;
    MPI_Status status;

    MPI_Init(&argc, &argv);
    MPI_Comm_size(MPI_COMM_WORLD, &world_size);
    MPI_Comm_rank(MPI_COMM_WORLD, &rank);

    // Проверка, чтобы N делилось на число процессов
    if (N % world_size != 0) {
        if (rank == 0) cout << "Error: N ne delitse na size" << endl;
        MPI_Finalize();
        return 0;
    }

    // Блочный подход
    int k = N / world_size;
    int ibeg = k * rank;
    int iend = k * (rank + 1);

    // Каждый процесс считает свою часть
    for (int i = ibeg; i < iend; i++) {
        ProcSum = ProcSum + i; // вместо i может быть x[i]
    }

    // Сбор данных на нулевом процессе
    if (rank == 0) {
        TotalSum = ProcSum;
        for (int i = 1; i < world_size; i++) {
            MPI_Recv(&ProcSum, 1, MPI_DOUBLE, i, 0, MPI_COMM_WORLD, &status);
            TotalSum = TotalSum + ProcSum;
        }
        cout << "Total Sum = " << TotalSum << endl;
    } else {
        // Остальные отправляют
        MPI_Send(&ProcSum, 1, MPI_DOUBLE, 0, 0, MPI_COMM_WORLD);
    }

    MPI_Finalize();
    return 0;
}
```

Шаблон 2. Сумма массива (Современный MPI_Reduce)

Более короткий и правильный вариант сбора данных в одну строчку.

```cpp
#include <iostream>
#include "mpi.h"
using namespace std;

int main(int argc, char** argv) {
    int rank, world_size, N = 100;
    double ProcSum = 0.0, TotalSum = 0.0;

    MPI_Init(&argc, &argv);
    MPI_Comm_size(MPI_COMM_WORLD, &world_size);
    MPI_Comm_rank(MPI_COMM_WORLD, &rank);

    int k = N / world_size;
    int ibeg = k * rank;
    int iend = k * (rank + 1);

    for (int i = ibeg; i < iend; i++) {
        ProcSum = ProcSum + i; 
    }

    // Сбор всех ProcSum в TotalSum на процессе 0
    MPI_Reduce(&ProcSum, &TotalSum, 1, MPI_DOUBLE, MPI_SUM, 0, MPI_COMM_WORLD);

    if (rank == 0) {
        cout << "Total Sum = " << TotalSum << endl;
    }

    MPI_Finalize();
    return 0;
}
```

Шаблон 3. Матрицы (Scatter / Gather)

Раздача и сбор кусков массива или матрицы (как в Лабе №10).

```cpp
#include <iostream>
#include <mpi.h>
#include <vector>
using namespace std;

int main(int argc, char** argv) {
    int rank, world_size, N = 100;
    MPI_Init(&argc, &argv);
    MPI_Comm_size(MPI_COMM_WORLD, &world_size);
    MPI_Comm_rank(MPI_COMM_WORLD, &rank);

    // Проверка делимости
    if (N % world_size != 0) {
        if (rank == 0) cout << "Error!" << endl;
        MPI_Finalize();
        return 0;
    }

    int elem = N / world_size; // сколько элементов достанется каждому
    
    vector<int> A(N), B(N), C(N); // полные массивы (живут на rank 0)
    vector<int> local_A(elem), local_B(elem), local_C(elem); // локальные куски

    if (rank == 0) {
        // Заполняем массивы A и B
        for (int i = 0; i < N; i++) {
            A[i] = i;
            B[i] = i;
        }
    }

    // Раздаем данные всем процессам
    MPI_Scatter(A.data(), elem, MPI_INT, local_A.data(), elem, MPI_INT, 0, MPI_COMM_WORLD);
    MPI_Scatter(B.data(), elem, MPI_INT, local_B.data(), elem, MPI_INT, 0, MPI_COMM_WORLD);

    // Каждый считает свою часть
    for (int i = 0; i < elem; i++) {
        local_C[i] = local_A[i] + local_B[i];
    }

    // Собираем обратно на 0 процесс
    MPI_Gather(local_C.data(), elem, MPI_INT, C.data(), elem, MPI_INT, 0, MPI_COMM_WORLD);

    if (rank == 0) {
        // Выводим C
    }

    MPI_Finalize();
    return 0;
}
```

Шаблон 4. Интеграл Симпсона (MPI + Reduce)

Комбинация блочного подхода и сбора результатов.

```cpp
#include <iostream>
#include "mpi.h"
using namespace std;

double f(double x) { return x * x; }

int main(int argc, char** argv) {
    int rank, world_size, N = 1000000;
    double a = 0.0, b = 1.0;
    double ProcSum = 0.0, TotalSum = 0.0;
    
    MPI_Init(&argc, &argv);
    MPI_Comm_size(MPI_COMM_WORLD, &world_size);
    MPI_Comm_rank(MPI_COMM_WORLD, &rank);

    if (N % world_size != 0) { MPI_Finalize(); return 0; }

    double h = (b - a) / N;
    int k = N / world_size;
    int ibeg = k * rank;
    int iend = k * (rank + 1);

    for (int i = ibeg; i < iend; i++) {
        double x = a + i * h;
        if (i == 0) ProcSum += f(x);
        else if (i % 2 == 1) ProcSum += 4 * f(x);
        else ProcSum += 2 * f(x);
    }
    
    // Последняя точка b
    if (rank == world_size - 1) ProcSum += f(b);

    // Сбор суммы на 0-м процессе
    MPI_Reduce(&ProcSum, &TotalSum, 1, MPI_DOUBLE, MPI_SUM, 0, MPI_COMM_WORLD);

    if (rank == 0) {
        TotalSum = TotalSum * h / 3;
        cout << "S = " << TotalSum << endl;
    }

    MPI_Finalize();
    return 0;
}
```

---
