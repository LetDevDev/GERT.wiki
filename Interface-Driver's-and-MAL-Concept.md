# Introduction
Interfaces are the driving force behind the Media Abstraction Layer. By implementing the minimum API and Instance requirements, anything can participate in the network as a communication media.
## Benefits
* Signalling and formatting as well as control signals can all be handled without intervention from the core libraries
* Flexibility: a single hardware interface can act as multiple software interfaces, even varying types
* Uniformity: Common operations such as sending, receiving, or shutting down an interface can be done without knowledge of the underlying implementation
## Driver Requirements:
The driver must register itself in the drivers table. It should also include the following functions:
* create(...) can take any number of arguments required, so long as the resulting interface is complaint. Must register the interface in the interfaces table with all instance methods
* save() must take no arguments and result in the creation of a file that can help recreate the interfaces automatically when load() is called
* load() must take no arguments and recreate all interfaces from the call to save. These interfaces must be registered to the interfaces table and have all instance methods
* remove() must take the interface's name and preform all needed cleanup actions

All created or loaded interfaces must contain the following instance methods (it is assumed that self is the first argument)
* send(dest,proto,data,via) must be able to generate a "gert_packet" event on a valid dest, via is optional, but is defined when the upper layer determines that re-direction is needed
* psend(source,dest,proto,data,via) like send, but for interfaces that allow spoofing
* resolve(dest) must return whether dest IP is responsive on the link, this must function even if the interface has no valid IP of its own or the dest is on a different network, ie. this operates on the link layer

The driver must be able to raise events on behalf of the interfaces using the following format:

"gert_packet" static, must always be this

receiving IP address, the address the packet had as its destination

sending IP address, the address associated with the sender

protocol number, the number of the protocol this packet is carrying

data, the raw data as received

