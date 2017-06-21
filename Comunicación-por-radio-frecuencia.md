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

### Modos de operación en Radio Frecuencia (PHY)
- Modo por defecto, a 50 kbps usando modulación FSK.
- Modo de largo alcance, 625 bps, esquema de espectro extendido.
- Modo de alta velocidad, 4Mbps.

### Formato de paquetes

Debido a que el RF core provee un motor de paquetes flexible, es posible realizar las siguientes operaciones.

- Ajustar tamaño y contenido a "preamble" y "syncword".
- Paquetes con tamaño fijo o variable, a través del campo length.
- Aplicar filtro por dirección a los paquetes (con el campo addres, seguido del campo length).
- Configurar chequeo CRC.

<table class="table table-striped table-bordered">
<thead>
<tr>
<th>&nbsp;</th>
<th>Preamble</th>
<th>Sync word</th>
<th>Length</th>
<th>Payload</th>
<th>CRC</th>
</tr>
</thead>
<tbody>
<tr>
<td>Size</td>
<td>4 bytes</td>
<td>4 bytes</td>
<td>1 byte</td>
<td>N bytes</td>
<td>2 bytes</td>
</tr>
<tr>
<td>Content</td>
<td>0x55555555</td>
<td>0x930b51de</td>
<td>125 byte</td>
<td>Application specific</td>
<td>0xXXYY</td>
</tr>
</tbody>
</table>