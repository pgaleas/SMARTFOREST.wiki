## Kernel de TI-RTOS
Se encuentra alojado en la ROM, sin embargo tambien utiliza una pequeña parte de la memoria flash y/o RAM.

### Scheduler
Es la funcion principal del kernel. Se asegura de que el hilo de mayor prioridad este corriendo.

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
<td>1</td>
<td>Hardware Interrupts(HWI)</td>
<td>Disparado por un evento de hardware. No pueden ser bloqueadas. Pueden ser desplazadas por otra hwi de mayor prioridad.
 Todas las HWI comparten el mismo stack</td>
</tr>
<tr>
<td>Software Interrupts(HWI)</td><td>jaja</td>
</tr>
</table>