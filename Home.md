Welcome to the Calliope-Radio-Scanner wiki!

The Program is split up into 4 parts:  
- The "antenna", written in Scratch on the Calliope Mini itself. You can find the .hex file [here](https://github.com/Cameo007/Calliope-Radio-Scanner/blob/main/CRS.hex).  
- The middleware, written in Rust communicates between the Calliope via USB/serial and the server. But it can also be used without the server. The code for that is not here yet.
- The backend (in Python, Flask). It transmitts data between the Rust middleware and the frontend. The code is [here](https://github.com/Cameo007/Calliope-Radio-Scanner/blob/main/crs-server.py).  
- The frontend, a website, which is not availible here yet.  
  
  
You can find the specification for the Rust-to-Calliope Communication [here](Rust-Spec).