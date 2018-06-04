A basic ICMP library comes bundled with this distribution, for now, it's quite basic, but does have a couple of useful features:

icmp.ping(dest,data,timeout) attempts to send a ping request to the given dest, which is an IP address. returns true on success, false otherwise. data and timeout are optional and determine the data to be sent, and the number of seconds to wait before considering the packet lost.

icmp.find_routes(interface) broadcasts a route discovery message onto the given interface's LAN and collects all the route replies.