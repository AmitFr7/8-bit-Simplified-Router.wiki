This is an implementation of an 8-bit Simplified Router (contenet addressed storage) in both Verilog HDL and Logisim.

* Verilog HDL - RTL design of the functionality specified below.
* Logisim - Gate-level implementation of the functionality as described below.

A router is a circuit which can be used to facilitate the routing of data packets from their source to their respective destinations. It does so by maintaining a table of pairs, each pair consists of an address and the output port to be used.

The router receives a packet that consists of data and the address that the packet must be delivered to. The router then looks up the output port corresponding to the destination address, stored in a table as shown below. If such an entry exists for the destination address in the routing table, the router forwards the packet to the required port. If such an entry does not exist, the router routes the data packet to a default port (port 00 in that implementation.

The router functionality consists of 2 phases:

1. **Setup Phase**: in that phase, the Routing Table (which specifies the destinations of 8 different addresses to their ports) is filled in. There are 4 ports (2-bits are required to describe them). By the end of the Setup Phase, the Routing Table is ready and would now be used in order to direct any data or message to its corresponding port (or to the default port, if the destination for the input message is not defined in the table).

2. **Active Phase**: in that phase, any input address is now searched for in the Routing Table, and the output would be the port relevant for that specific address, as described above.

* Note that throughout both phases the Routing Table could be reset using the "reset" signal (which is an asynchronous active HIGH signal, and therefore will reset the table at any given time and will not be limited to constraints of the clock signal's period).

Example for a Routing Table (the one that is used in the Verilog's implementation's test bench):

Address Port
00101010 10
11011100 00
11111001 01
00101001 01
11000110 10
11011011 11
10010011 00
10101010 10

