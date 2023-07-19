Welcome to the Calliope-Radio-Scanner wiki!

The Program is split up into 4 parts:  
One part is written with scratch, for the Calliope Mini itself. You can find the .hex file [here](https://github.com/Cameo007/Calliope-Radio-Scanner/blob/main/CRS.hex).  
The middleware is written in Rust and communicates between the calliope via USB/serial and the server. The code for that is not here yet.
Next we have the server (in python, flask). It transmitts data between the rust middleware and the frontend. The code is [here](https://github.com/Cameo007/Calliope-Radio-Scanner/blob/main/crs-server.py).  
The last piece is the frontend, a website, which is not availible here yet.  
  
  
You can find the specification for the RUST-to-Calliope Communication [here](Rust-Spec).