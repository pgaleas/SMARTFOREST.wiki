### SmartRF Studio

Se utiliza para testear y evaluar configuraciones RF. También puede recibir paquetes cuando esta conectado al dispositivo. Por otro lado, también permite exportar el código generado para añadirlo a nuestro proyecto. El código generado consta de estructuras en C, que realizan la configuración para la comunicación RF sobreescribiendo la anterior.

## TI-RTOS Driver RF

El RF core es sólo accedido mediante el RF driver. Este driver provee funciones para configurar el RF core y ejecutar diversos comandos. Los comandos se dividen en 3 tipos:

- Comandos inmediatos
- Comandos directos
- Comandos de radio operación

Los comandos inmediatos y los directos y retornan un resultado al ser completados. Normalmente usados para configurar el RF core e interactuar con comandos de operación de radiofrecuencia que se estén ejecutando actualmente.
Los comandos de radio operación son mucho más complejos. Soportan varios triggers, y pueden ser encadenados para crear comandos mas sofisticados.

> Api: [drive]:\ti\simplelink_cc13x0_sdk_x_x_x_x\docs\tidrivers\tidriversAPIs.html

