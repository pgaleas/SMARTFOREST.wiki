# EasyLink API

Es una capa de abstracción sobre el driver RF que provee el kernel de TI RTOS, creado como un punto inicial para clientes planeando crear un protocolo Sub1G.

## Vista General

### Inicialización

     EasyLink_init(); // Inicializa y abre el driver RF, configurando un esquema de modulacion pasado a esta función.

> Rx y Tx pueden operar independiente del otro.