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

## 