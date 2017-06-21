# EasyLink API

Es una capa de abstracción sobre el driver RF que provee el kernel de TI RTOS, creado como un punto inicial para clientes planeando crear un protocolo Sub1G.

## Vista General

### Inicialización

     EasyLink_init(); // Inicializa y abre el driver RF, configurando un esquema de modulacion pasado a esta función.

- Rx y Tx pueden operar independiente del otro.

### Recepción de datos
        
     //Establece recepción de datos RX
     EasyLink_receive(); // Bloquea
     //or
     EasyLink_receiveAsync(); // Sin bloqueo
     EasyLink_abort(); // Aborta una operacion Async

- La ejecución es inmediata o programada(scheduled).
- Esta API no puede añadir mensajes a una queue, asi que llamar otra api mientras ocurre la operacion Async retornará un error EasyLink_Status_Busy_Error.

### Transmisión de datos

      //Habilita transmisión de datos
      EasyLink_transmit();
      //or
      EasyLink_transmitAsync();
      EasyLink_abort();

- Puede ejecutarse de manera inmediata o programada(scheduled).
- Esta API no puede añadir mensajes a una queue, asi que llamar otra api mientras ocurre la operacion Async retornará un error EasyLink_Status_Busy_Error.

## Estructura del Frame de datos

Esta API implementa un header básico para transmitir y recibir datos. Este header soporta direccionamiento para una topologia estrella o punto a punto con ack's.

<table><thead><th>Length (1B)</th><th>Address([1-64b])</th><th>Payload</th></thead></table>

## API

<table class="table table-striped table-bordered">
<thead>
<tr>
<th>Funciones API</th>
<th>Descripción</th>
</tr>
</thead>
<tbody>
<tr>
<td>EasyLink_init()</td>
<td>Inicializa y abre el driver</td>
</tr>
<tr>
<td>EasyLink_transmit()</td>
<td>Transmite mientras bloquea</td>
</tr>
<tr>
<td>EasyLink_transmitAsync()</td>
<td>Transmite sin bloquear</td>
</tr>
<tr>
<td>EasyLink_receive()</td>
<td>Recibe mientras bloquea</td>
</tr>
<tr>
<td>EasyLink_receiveAsync()</td>
<td>Recibe sin bloquear</td>
</tr>
<tr>
<td>EasyLink_abort()</td>
<td>Aborta una llamada que no bloquea</td>
</tr>
<tr>
<td>EasyLink_GetIeeeAddr()</td>
<td>Obtiene la dirección IEEE</td>
</tr>
<tr>
<td>EasyLink_EnableRxAddrFilter()</td>
<td>Habilita/Deshabilita el filtrado por Address en RX</td>
</tr>
<tr>
<td>EasyLink_SetFreq()</td>
<td>Configura la frecuencia</td>
</tr>
<tr>
<td>EasyLink_GetFreq()</td>
<td>Obtiene la frecuencia</td>
</tr>
<tr>
<td>EasyLink_SetRfPwr()</td>
<td>Configura la ganancia de TX</td>
</tr>
<tr>
<td>EasyLink_GetRfPwr()</td>
<td>Obtiene la ganancia de TX</td>
</tr>
<tr>
<td>EasyLink_getAbsTime()</td>
<td>Obtiene el tiempo absoluto de la radio</td>
</tr>
<tr>
<td>EasyLink_setCtrl()</td>
<td>Realiza configuraciones avanzadas</td>
</tr>
<tr>
<td>EasyLink_getCtrl()</td>
<td>Obtiene las configuraciones avanzadas</td>
</tr>
</tbody>
</table>