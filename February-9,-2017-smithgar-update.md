# Progress
Matthew and Cody have been working on implementing OVS created GRE tunnels. They have Ciao down running and have been developing using that.

I moved our Ciao cluster off of the OSU network onto a LAN running off of the switch Intel is lending us. I'm running the switch in layer 3 mode which allows me to use its built in DHCP server. I'm hoping this will resolve the problems getting IP addresses for the CNCI VMs. I have Nucs 0 through 3 connected to the LAN, and I'm working on getting Ciao running on them. Cody is currently using Nuc4 for his development environment.

# Issues
I had some trouble getting the switch set up due to my unfamiliarity with its configuration software which took one development day to get working. 

The current issue I am having is cleaning out the old configuration we had set for Ciao. The Ansible deployment is still using the old hostname (fw-dear205-ciao-nuc1.engr.oregonstate.edu) for Nuc1 when trying to connect to the Keystone server which is breaking the deployment. Git grep isn't showing the hostname as being hard coded anywhere in the config, but it is coming from somewhere.

# Next Steps
Next week I will figure out the configuration issues and start gathering metrics. I also need to get an instance of Ciao down running so I can help out with development.