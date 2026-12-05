Шпаргалка: шаблоны OpenMP и MPI для контрольной

OpenMP (Общая память, потоки)

1. Распараллеливание цикла с разными Schedule

```cpp
#include <iostream>
#include <omp.h>
using namespace std;

int main() {
    omp_set_num_threads(4); // задаем 4 нити
    int i;
    
    // Директива parallel + for
    #pragma omp parallel for schedule(static, 1) 
    // Варианты schedule: (static), (dynamic), (guided)
    for (i = 0; i < 10; i++) {
        cout << "Нить " << omp_get_thread_num() << " итерация " << i << endl;
    }
    return 0;
}
```

2. Суммирование (Reduction)

```cpp
#include <iostream>
#include <omp.h>
using namespace std;

int main() {
    int i, N = 100;
    double s = 0; // общая сумма

    #pragma omp parallel for reduction(+:s)
    for (i = 1; i <= N; i++) {
        s = s + i; // каждый поток копит свою сумму, в конце складываются
    }
    cout << "Сумма = " << s << endl;
    return 0;
}
```

3. Вычисление интеграла

```cpp
#include <iostream>
#include <omp.h>
using namespace std;

int main() {
    int N = 1000000;
    double h = 1.0 / N;
    double sum = 0;

    #pragma omp parallel for reduction(+:sum) schedule(static)
    for (int i = 0; i < N; i++) {
        double x = i * h;
        // Формула (например, 4 / (1 + x*x) для Пи)
        sum += (4.0 / (1.0 + x * x)); 
    }
    double pi = sum * h;
    cout << "Pi = " << pi << endl;
    return 0;
}
```

---

MPI (Распределенная память, процессы)

1. Сумма элементов массива (Send/Recv, блочный подход)

```cpp
#include <iostream>
#include "mpi.h"
using namespace std;

int main(int argc, char** argv) {
    int rank, world_size, N = 100;
    double ProcSum = 0.0, TotalSum;
    MPI_Status status;

    MPI_Init(&argc, &argv);
    MPI_Comm_size(MPI_COMM_WORLD, &world_size);
    MPI_Comm_rank(MPI_COMM_WORLD, &rank);

    // Блочный подход
    int k = N / world_size;
    int ibeg = k * rank;
    int iend = k * (rank + 1);

    // Локальный подсчет
    for (int i = ibeg; i < iend; i++) {
        ProcSum = ProcSum + i; // или x[i]
    }

    // Сбор данных
    if (rank == 0) {
        TotalSum = ProcSum;
        for (int i = 1; i < world_size; i++) {
            MPI_Recv(&ProcSum, 1, MPI_DOUBLE, i, 0, MPI_COMM_WORLD, &status);
            TotalSum = TotalSum + ProcSum;
        }
        cout << "Итог: " << TotalSum << endl;
    } else {
        MPI_Send(&ProcSum, 1, MPI_DOUBLE, 0, 0, MPI_COMM_WORLD);
    }

    MPI_Finalize();
    return 0;
}
```

2. Коллективные операции (Scatter / Gather)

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

    int elements_per_proc = N / world_size; // N должно делиться на size!
    
    vector<int> A(N), B(N), C(N);
    vector<int> local_A(elements_per_proc), local_B(elements_per_proc), local_C(elements_per_proc);

    if (rank == 0) {
        // Заполняем матрицы А и В
    }

    // Раздаем куски массива
    MPI_Scatter(A.data(), elements_per_proc, MPI_INT, local_A.data(), elements_per_proc, MPI_INT, 0, MPI_COMM_WORLD);
    MPI_Scatter(B.data(), elements_per_proc, MPI_INT, local_B.data(), elements_per_proc, MPI_INT, 0, MPI_COMM_WORLD);

    // Каждый считает свой кусок
    for (int i = 0; i < elements_per_proc; i++) {
        local_C[i] = local_A[i] + local_B[i];
    }

    // Собираем обратно
    MPI_Gather(local_C.data(), elements_per_proc, MPI_INT, C.data(), elements_per_proc, MPI_INT, 0, MPI_COMM_WORLD);

    if (rank == 0) {
        // Вывод результата
    }
    MPI_Finalize();
    return 0;
}
```

3. MPI-версия интеграла Симпсона (с Reduce)

```cpp
// ... инициализация MPI ...
    int k = N / world_size;
    int ibeg = k * rank;
    int iend = k * (rank + 1);
    double ProcSum = 0, TotalSum, h = (b - a) / N;

    for (int i = ibeg; i < iend; i++) {
        double x = a + i * h;
        if (i == 0) ProcSum += f(x);
        else if (i % 2 == 1) ProcSum += 4 * f(x);
        else ProcSum += 2 * f(x);
    }
    if (rank == world_size - 1) ProcSum += f(b); // последняя точка

    // Сборка через Reduce (вместо Send/Recv)
    MPI_Reduce(&ProcSum, &TotalSum, 1, MPI_DOUBLE, MPI_SUM, 0, MPI_COMM_WORLD);
    
    if (rank == 0) {
        TotalSum = TotalSum * h / 3;
        cout << "S = " << TotalSum;
    }
// ... Finalize ...
```
