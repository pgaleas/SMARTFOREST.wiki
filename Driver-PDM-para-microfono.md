### Libreria

`#include <ti/drivers/pdm/PDMCC26XX.h>`

## Resumen

Este driver permite un streaming de audio pdm continuo desde el micrófono. Además permite encender el micrófono.

Ejecuta dos operaciones que requieren de procesamiento.

- Conversión PDM a PCM
- Compresión PCM (opcional)

Procesa 256 bytes de data PDM a la vez, muestreado a 1.024 Mbps. Este buffer por tanto se llena aproximadamente cada 2 ms.
Un Frame de "PDMCC26XX_Params.retBufSizeInBytes" bytes de PCM menos 4 bytes de metadata son provistos a la aplicación despues de ser llenados por completo o una parte de uno o mas buffers de 64 bytes de datos PCM derivados de los 256 bytes de data PDM. El frame PCM resultante provisto a la aplicacion es una señal PCM de 16bit muestreada a 16KHz.

> El driver crea una tarea (task) separada para ejecutarse.
> La aplicación debe permitir al task del driver ejecutarse lo suficientemente frecuente para procesar la data que recive del driver I2S, es decir cada 2ms.

[wiki](http://software-dl.ti.com/dsps/dsps_public_sw/sdo_sb/targetcontent/tirtos/2_20_00_06/exports/tirtos_full_2_20_00_06/products/tidrivers_full_2_20_00_08/docs/doxygen/html/_p_d_m_c_c26_x_x_8h.html)