## Resumen datos microfono

> [microphone design](http://imgur.com/a/G3fcN)

- De bajo consumo. 230uA en modo low-power
- Inmunidad a las radio frecuencias
- Multiples modos ( Sleep, low-power, standar performance )
- SNR de 64dB

Consiste en un sensor acústico, con un buffer de entrada de bajo ruido, y un modulador sigma-delta.

Desde un modo de operación se puede pasar a cualquiera de los otros dos.

### Standar Performance Mode

3.6>=Vdd>=1.62V

1.024MHz<=fclock<=2.475MHz

3.072MHz<=fclock<=4.8MHz

### Low-Power Mode

3.6>=Vdd>=1.62V

351KHz<=fclock<=800KHz

### Sleep mode

3.6>=Vdd>=1.62V

fclock<=250KHz