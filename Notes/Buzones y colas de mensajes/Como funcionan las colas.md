## 1. Para usar colas
Primeramente para crear esta cola se usa:
```c
#include <sys/msg.h>
int msget(key_t key, int msg_flags);
```
- En este caso `key` se refiere a una `"System file ipc key".` Si se usa la misma key se accedería a la misma cola ( osea se asignaría el mismo msgid, que seria el valor que devuelve `msget`).  
	-  **`KEY`** ->es un valor entero (o generado con `ftok`) que identifica la cola.
- Por otro lado `msg_flags`,   sus primeros 9 bits son **file permissions** como "r" para leer, "w" para escribir. 
	- **`IPC_CREAT`** → indica que si la cola no existe, **se debe crear**.
	- **`0666`** → permisos de lectura y escritura (en octal) para todos los usuarios.
## Para enviar mensajes
Se usa la siguiente función:
```c
int msgsnd(int msqid, const void* msgp, size_t msgsz, int msgflg);
```
- En esta función lo que se hace es enviar un mensaje a la cola. Los parámetros son los siguientes:
- `msqid`: El id de la cola, el cual se consigue con `msget`.
- `msgp`: Se refiere a un puntero hacia la estructura de datos que se quiera enviar. Esta estructura tiene que tener el siguiente formato:
```c
struct msgbuf{ // el nombre puede se cualquiera
	long myType; // este es el unico requisito  para el buffer
	/**
	Datos que se quieran enviar.
	*/
};
```
- `msgsz`:Es el tamaño de la estructura que se quiere enviar. **Para este parámetro el long no cuenta dentro de su tamaño**, por lo que al pasarlo se debería de hacer algo así:
```c
sizeof(msgbuf) - sizeof(long) // esto para que no se tome en cuenta el tamano del long
```
