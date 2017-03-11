# Progress
This week we made some good progress. Right now we are calling the OVS CLI tool in Go to create bridges.
See Cody's blog post for more details on how this works. This is easier to use, and faster on development time than using a library. It should also simplify the process of creating nvGRE and VxLAN bridges.

We discussed this with the client and they are fine with this approach.

I connected three docker containers to an OVS bridge, ran a DHCP server in 1 of them, and had the other docker containers request IP addresses from the DHCP server to confirm that the DHCP server in the CNCIs should work with the OVS bridges.

# Issues
I spent a little bit of time fighting with Docker and dynamically assigned IP addresses. It ends up that 

# Next Steps
We need to add configuration to Ciao to enable switching between OVS and Linux bridges.