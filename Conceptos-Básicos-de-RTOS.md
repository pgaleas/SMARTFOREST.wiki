# RTOS

>Un sistema RTOS es un sistema que tiene la intención de servir aplicaciones en tiempo real de proceso de datos tan rápido como estos lleguen, típicamente sin delay de buffer.

### Principales características:
- Latencia mínima de interrupciones.
- Latencia mínima de cambio de hilos.
- Determinístico: Se requiere saber que tanto demoran los procesos.
- Software estructurado.
- Escalabilidad: Puede escalar de una aplicación simple a una compleja con la ayuda de stacks, drivers, file system, etc.
- Desarrollo sin sobrecarga: Deja al desarrollador enfocarse en su aplicación.

Para un RTOS es más valioso que tan rápido o que tan predecible este responde que la cantidad de trabajo que puede realizar en un tiempo dado.

## Tipos de hilos
* Interrupt Service Routine(ISR): Iniciado por interrupciones por hardware. Todas las ISR pertenecen al mismo stack.
* Task: A diferencia de las ISR, es un hilo de larga vida. Es un hilo que se puede bloquear mientras espera por un evento. Cada Task tiene su propio stack.
* Idle: Es el hilo de menor prioridad. Solo se ejecuta cuando ningún otro hilo lo hace.

## Schedulers
Son quienes deciden que hilo se debe ejecutar y cuando.
- Preemptive Scheduler: Corre el hilo hasta que este finaliza, un hilo de mayor prioridad requiere correrse o el hilo se rinde esperando por recursos.
- Time-slice Scheduling: Garantiza que cada hilo tendrá un espacio para ejecutarse.

## Otros terminos:
- Thread-safe: Pieza de codigo que manipula estructuras de datos compartidas, tal que garantiza acceso correcto por multiples hilos al mismo tiempo.
- Task bloqueado: Un task esta bloqueado si esta esperando por un recurso y no esta consumiendo cpu. Ej: Task_sleep(), Semaphore_pend().
- Bare-metal: Apliacion que no usa RTOS.
