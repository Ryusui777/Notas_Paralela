## Crear memoria compartida
Para crear memoria compartida se usa la siguiente función:
```c
// Prototipo
int shnmget(key_t key, size_t size, int shflg); // Retorna shmid
```
Los parámetros son los siguientes:
- `key`: Como en [[Como funcionan las colas]] es un valor el cual se usa para identificar el segmento de memoria compartida.
- `size`: Tamaño en bytes del segmento.
- `shflag`: Se usan igual que en [[Como funcionan las colas]].
## Acceder memoria compartida
Para acceder a memoria se usa:
```c
// Prototipo
void* shmat(int shmid, const void *shmaddr, int shmflg); // Shared Memory Attach 
```
Esta función lo que hace es conectar con el segmento de memoria compartida, su valor de retorno es un puntero hacia dicho segmento si la conexión fue exitosa, sino un -1. Sus parámetros son los siguientes:
- `shmid`: "Shared memory id", como en [[Como funcionan las colas]] se refiere al id del segmento de memoria compartida.
- `shmaddr`: Se refiere a la dirección a la cual se quiere conectar la memoria, en practica se pasa nulo/0 y el S.O asigna una dirección apropiada automáticamente.
- `shmflg`: flags para indicar acceso a esta memoria.
	- **SHM_RDONLY**: para solo permitir lectura
	- **0**: default, read/write 

## Borrar memoria compartida
Para esto se usa:
```c
shmctl(shmid, IPC_RMID, NULL)
```
Esta parte simplemente borra