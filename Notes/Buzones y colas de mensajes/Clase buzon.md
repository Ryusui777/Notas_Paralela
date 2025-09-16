```c
#include <sys.msg>
#include <iostream>
#define KEY 0x1251

class Buzon{ 
	public:
	int owner;
	int msqid;
	
	Buzon(int owner = 1){
		this->owner = owner;
		this->msqid = msgget(KEY, IPC_CREAT | 0666); // al usar el | y 0666 decimos "crea la cola si no existe y asignale permismos"
		
		if(-1 == msqid){
			std::cerr << "Hubo un error creando la cola" << std::endl; 
		}
		else{
			std::cout << "La cola fue creada con un msqid = " << msqid << std::endl;
		}
	}
	
	~Buzon(){
		if(owner){
			if(-1 == msgctl(msqid, IPC_RMID, NULL)){
				perror("Error al tratar de destuir cola");
			}
		}
	}

};


```