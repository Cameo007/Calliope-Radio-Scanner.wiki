This is the specification that is used by rust and  the calliope mini to communicate with each other via USB/serial.  

## Rust to Calliope
| Signal | Meaning |
| ------ | ------- |
| ``MODE:<MODE>`` | Change the mode of the calliope mini. Options for ``<MODE>`` are: ``COMMUNICATOR`` (scans a single channel and sends logs to the middleware), ``SCANNER`` (scans the network for networks by searching each network manually and listening for singals) and ``TESTER`` (Sends test signals on a specified channel) |
| ``WHOAREYOU`` | Ask for the current mode. Answer is the last ``<MODE>`` sent or an empty string if the device was not yet used. | 
| ``USED`` | Ask for if the device was connected before. Answer is ``true`` or ``false`` |
| ``SCANNER:RESTART`` | Restarts the scanner. The scannner will resume scanning at channel 0. |
| ``COMMUNICATOR_CHANNEL:<CHANNEL>`` | Set the channel the communicator should use in the future. |
| ``TESTER_CHANNEL:<CHANNEL>`` | Set the channel the tester should usein the future for testing. |