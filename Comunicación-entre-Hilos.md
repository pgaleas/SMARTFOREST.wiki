Semaphores: Objeto que permite controlar el acceso a recursos compartidos por hilos. Puede ser utilizado para sincronización o exclusión mútua de distintos Task.

Se dice que un semaphore es contador cuando maneja muchos elementos en una linked list.

    Semaphore_post(semHandle);//Notifica a los Task que estan esperando por el semaforo
    Semaphore_pend(semHandle,[option]);//Bloquea Task hasta llamada a Semaphore_post. Ej option: BIOS_WAIT_FOREVER

Mailboxes: Pasar mensajes entre hilos. Puede ser usado en Hwi, Swi o Task, debido a que se designan los timeouts.

     Mailbox_MbxElem elem;//Elemento de mailbox
     MsgObj obj;
     mbxHandle = Mailbox_create(sizeof(MsgObj),NUMMSG,NULL,Error_IGNORE); //Crea un mailbox.
     Mailbox_post(mbxHandle,&msg,BIOS_NO_WAIT); //Postea un mensaje notificando a quienes esten esperando.
     Mailbox_pend(mbxHandle,&msg,BIOS_WAIT_FOREVER); //Espera un mensaje hasta que este llegue.

Queues: Listas doblemente enlazadas.

    Queue_Elem elemento;//Elemento de cola. Tiene metodos de next y prev.
    Queue_put(queueHandle,(Queue_Elem *) [struct var]); //Añade un elemento a la cola
    Queue_get(queueHandle); //Remueve un elemento de la cola

Events: Habilita la sincronización entre hilos a través de eventos.