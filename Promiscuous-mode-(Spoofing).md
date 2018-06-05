This mode, which should be implemented by all interfaces, is a special field to allow an interface to act on behalf of, or spoof, another interface, this is useful for simple routing applications, where the receiving client needs to know where the packet came from, rather than who just sent it. This mode is to be implemented in the following ways:

an is_promiscuous flag is set on the interface and the driver saves it.

when the driver loads this interface, it notes the flag and adds it's psend function

When the driver receives a low-level message on this interface, regardless of cause, it will raise it as an event

In addition to cross-interface routing, this could be useful for virtualization platforms, were all interfaces are unique only by address