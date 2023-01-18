# Welcome to the packet_parser_program wiki!

The goal of this project is to create a python based packet parser, such that a different script can use the parsed information to do stuff.

To start using this library, the "main" function is 
[parse_Packet.py](https://github.com/jebryce/packet_parser_program/wiki/parse_Packet.py)
which, given a bytes object containing the entirety of a Ethernet frame, will return a custom object that contains the parsed data and some extra information that helps describe the parsed data.

There is also a convenience class that prints the data; 
[print_Packet.py]()
which, given the custom object that 
[parse_Packet.py](https://github.com/jebryce/packet_parser_program/wiki/parse_Packet.py)
returns, will format and print said parsed data and extra information to the screen or a file (or both!).

See
[Functions](https://github.com/jebryce/packet_parser_program/wiki/Functions)
for more information about the methods or functions that are used.

See 
[Protocols]()
for more information about the current implemented protocols and instructions on how to add 