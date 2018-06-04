This software comes bundled with a simple DHCP client API. This API provides 2 functions:

dhcp.link_local which accepts an interface a an argument, and will attempt to allocate a random free link local (000000/FFFF00) address to it

dhcp.request which accepts an interface a an argument, and will attempt to obtain an address from a server, on success will also accept metadata, such as a default route and other routes if none exist