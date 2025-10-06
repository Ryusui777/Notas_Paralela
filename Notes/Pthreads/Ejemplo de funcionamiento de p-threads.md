```c
// file: pthread_example.cpp
// Compilar en Linux/Unix: g++ pthread_example.cpp -o pthread_example -pthread

#include <iostream>
#include <pthread.h>
#include <unistd.h> // para sleep()

void* task1(void* arg) {
    for (int i = 0; i < 5; i++) {
        std::cout << "Task 1 - step " << i << std::endl;
        sleep(1); // pausa de 1 segundo
    }
    return nullptr;
}

void* task2(void* arg) {
    for (int i = 0; i < 5; i++) {
        std::cout << "Task 2 - step " << i << std::endl;
        sleep(2); // pausa de 2 segundos
    }
    return nullptr;
}

int main() {
    pthread_t t1, t2;

    // Crear hilos
    pthread_create(&t1, nullptr, task1, nullptr);
    pthread_create(&t2, nullptr, task2, nullptr);

    // Esperar que los hilos terminen
    pthread_join(t1, nullptr);
    pthread_join(t2, nullptr);

    std::cout << "All tasks finished!" << std::endl;
    return 0;
}

```