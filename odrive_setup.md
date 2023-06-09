# Getting ODrive integration to work

Has been a bit of a learning curve and collection of notes. Hoverboard motors are possible, but better options are out there.

* READ THE DOCS!!! Get in the Discord!!!
* 223 capacitors soldered from hall sensor to ground on v3.6 (S1 doesn't need this)
* pip install odrive
* use odrivetool to configure the controller via their [Online Documentation](https://docs.odriverobotics.com/v/0.5.4/hoverboard.html)
* use odrivetool to configure uart_a interface via their [Online Documentation](https://docs.odriverobotics.com/v/0.5.4/uart.html)

Still having issues... you missed the first one ;)

* very sensitive to ground loops, get USB isolation board, ferrite rings on motor wires, and if going the serial/teensy route, serial isolation board and pray that you didn't let any of the magic smoke out of any of the chips.

I still plan to test this current code, but plan on going to a CAN bus in the future.