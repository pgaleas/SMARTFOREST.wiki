## Kernel de TI-RTOS
Se encuentra alojado en la ROM, sin embargo tambien utiliza una pequeña parte de la memoria flash y/o RAM. Es parte fundamental del sistema operativo, y el principal responsable de dar acceso al hardware y la gestión de recursos. Por otro lado, también debe encargarse de decidir que tarea debe ejecutarse y en que momento.

### Scheduler
Es la funcion principal del kernel. Se asegura de que el hilo de mayor prioridad este corriendo. El Scheduler es del tipo preemptive.

### Tipos de hilos
- Hardware Interrupts(HWI)
- Software Interrupts(HWI)
- Task
- Idle

<table>
<thead>
<th>Nivel de Prioridad</th>
<th>Tipo de hilo</th>
<th>Descripcion</th>
</thead>
<tr>
<td>Mas alta</td>
<td>Hardware Interrupts(HWI)</td>
<td>Disparado por un evento de hardware. No pueden ser bloqueadas. Pueden ser desplazadas por otra hwi de mayor prioridad.
 Todas las HWI comparten el mismo stack. La aplicación puede designar que una interrupción sea zero-latency. Es decir que el scheduler no interactue con esa interrupción, teniendo como contraparte que no pueden llamar a las api del scheduler del kernel.</td>
</tr>
<tr>
<td>Alta</td>
<td>Software Interrupts(SWI)</td>
<td>Iniciadas por software. Comparte el mismo stack que las HWI.</td>
</tr>
<tr>
<td>Baja</td>
<td>Task</td>
<td>Tiene su propio stack. Debido a esto puede bloquearse. No existe un número limitado de task, pero si recursos limitados.
</tr>
<tr>
<td>Mas baja</td>
<td>Idle</td>
<td>Es un task que corre a la mas baja prioridad (cero). Sirve para correr tareas en segundo plano. Es el lugar donde los dispositivos deben ser colocados en low power modes.</td>
</tr>
</table>

    //Hardware Interrupts
    Hwi_disable(); // Deshabilita interrupciones por hardware
    Hwi_restore(); // Habilita interrupciones por hardware
      
    //Task
    Void workTaskFunc(UArg arg0, UArg arg1)
    {
      while (1) {
        //Realiza accion
        //...
        Task_sleep(ticks);//Bloquea el hilo por determinada cantidad de ticks
      }
    }
    Task_Params workTaskParams;
    static uint8_t workTaskStack[STACKSIZE];

    int main(void){
      //...
      Task_Params_init(&workTaskParams);
      workTaskParams.stackSize = STACKSIZE;
      workTaskParams.priority = 2;
      workTaskParams.stack = &workTaskStack;

      Task_construct(&workTask, workTaskFunc, &workTaskParams, NULL);
      /...
    }

### Servicios de Timing
- Timer: Permite la administración de timers por hardware.
- Clock: TI-RTOS por defecto utiliza un timer para manejar servicios como por ejemplo "Task_sleep(milisegundos)". Las aplicaciones pueden insertar funciones en este modulo para que sean llamadas con la frecuencia que uno pida. Pueden ser llamadas una sola vez o de manera periódica.
- Seconds: Acceso front-end al RTC(timer) del dispositivo.

### Manejadores de memoria

Ti-RTOS ofrece una amplia variedad de manejadores de memoria. En la tabla siguiente, se muestran los principales manejadores.

<table class="table table-striped table-bordered">
<thead>
<tr>
<th>Heap</th>
<th>Descripción</th>
<th>Razones para usarse</th>
</tr>
</thead>
<tbody>
<tr>
<td>HeapMem</td>
<td>Asignación de memoria variable</td>
<td>Muy flexible</td>
</tr>
<tr>
<td>HeapBuf</td>
<td>Asignación de memoria fija</td>
<td>Rápido y determinístico</td>
</tr>
<tr>
<td>HeapMultiBuf</td>
<td>Asignación de memoria fija multiple</td>
<td>Rápido y determinístico</td>
</tr>
<tr>
<td>HeapMin</td>
<td>Tamaño variable, solo incremental</td>
<td>Rápido y deterministico. Imposible llamar función free</td>
</tr>
<tr>
<td>HeapTrack</td>
<td>Apilamiento de diagnostico del heap</td>
<td>Ayuda a encontrar fugas de memoria, corrupciones, etc.</td>
</tr>
</tbody>
</table>

> - Trabaja por debajo de funciones como Memory_alloc(), Memory_free(), malloc() y free().
> - TI-RTOS crea un system heap por defecto. Este es usado al pasar NULL para el IHeapHandle en las funciones Memory_alloc() y Memory_free(). Además, es usado en las funciones malloc() y free().
> - El system heap  por default es del tipo heapMem y su tamaño es controlado por la configuración escrita en los linker command files.
> - Una aplicación puede tener mas de un heap.
> - Es común utilizar una heapMem como system heap y una heapBuf para bloques de tamaño fijo, incrementando la velocidad de asignación de memoria y de liberación de esta, sin fragmentaciones externas.

## Configuración TI-RTOS

El archivo .csfg es un archivo JavaScript, que puede ser editado como archivo de texto, el cual genera las librerias y objetos kernel. Este puede ser incluido en el proyecto o direccionado.

## Debugging

### RTOS Object Viewer(ROV)

Permite observar el estado del kernel.

- Permite observar tasks, su prioridad y su stack usage.
- Información relevante para manejo de excepciones.
- "Bios->Scan for errors" Es una manera fácil y rápida de determinar si RTOS esta en un mal estado( data corrupta, pila estropeada, etc...) 
- No sobrecarga el dispositivo. Lee memoria vía emulación.

Acción: Tools->RTOS Object Viewer(ROV)

> Para que aparezca el menu Tools en la barra de CCS es necesario entrar en modo debug antes.

### RTOS Object Viewer (Versión Beta)

Acción: Tools->Runtime Object Viewer (beta)
Alias: ROV2

- Se puede obtener toda la información ya dispuesta por ROV..
- Incluye soporte de gráficas.
- Se puede guardar la sesion como un dashboard, así la próxima vez que importes ese dashboard tendrás tu vista personalizada.
- Los ejemplos de Ti-RTOS traen un dashboard llamado overview.rov.json.
- Para cargar un dashboard, simplemente se debe apretar el boton "import a dashboard".

### System Analyzer

Permite observar de manera visual los siguientes elementos.

- Gráfico de ejecución.
- Carga de CPU.
- Tiempos ave/max/min de ejecución para segmentos de código. Esto se logra mediante grabaciones de logging en el objetivo.
