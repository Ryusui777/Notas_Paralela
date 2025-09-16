La idea al trabajar on threads es usar un sistema con memoria compartida. Donde todos los cpu's o cores comparten un mismo espacio de memoria. Por lo que hay que tener ciertos factores en cuenta:
- Secciones criticas.
- Condiciones de carrera
Y en general todos los hazard que vienen al trabajar con memoria compartida en procesos, y para combatir eso hay que usar medidas como mutex, semáforos, entre otras.
# Como usar p-threads
## Creando un hilo 
Para crear un hilo se usa una función con el siguiente prototipo:
```c
#include <pthread.h>
       int pthread_create(pthread_t *restrict thread,
                          const pthread_attr_t *restrict attr,
                          typeof(void *(void *)) *start_routine,
                          void *restrict arg);
	/**
	La palabra restrict se refiere a cualidades el puntero, no es un tipo en si
	*/
```
Parámetros:
- **`ptread_t* restrict thread`** -> Es un puntero hacia el struct del hilo que se quiere que ejecute la subroutine. 
- **`const pthread_attr_t* restrict attr`** -> Son atributos del hilo, en practica se pasa simplemente `NULL`. Pero algunos atributos pueden ser:
	- Tamaño de pila del hilo
	- Política de planificación
	- Si el hilo es joinble o detached 
- **`typeof(void*(void*))* start_routine`** -> Puntero hacia la función/[[Trabajando con threads#Función/subroutine para un hilo |sub-rutina]] que se quiere que ejecute el hilo. 
- **`void* restrict arg`** -> Argumentos que se van a pasar a la sub-rutina

### Función/subroutine para un hilo 
Para usar p-threads se necesita una sub-rutina, la cual se puede ver como una función. Esta seria la tarea para el thread, y tiene el siguiente prototipo:
```c
void * hilo_haga(void* rank);
```
- **return:** void*, si la función devuelve algo debe de devolverlo como void*
- **rank:** void*, parámetros para la función también se pasan por medio de un void*.

### Hay que compilar la biblioteca
```sh
gcc ... -lptrhead
```

