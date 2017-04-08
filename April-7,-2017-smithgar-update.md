# Progress
Over break Cody and I spent some time pair programming and made modifications to the Bridge struct that is passed around in Ciao. This struct is used to track bridges, and we had been bypassing it when they are created. We added a mode the the bridge to track OVS or Linux bridge type, and modified the `create()`, `destroy()`, `enable()`, and `disable()` methods to have different behavior depending on which mode is set.

# Issues
We spent about 5 hours on Wednesday working together in a collaboration room and discovered problems with our dependencies. OVS is not being installed on tenant VMs. We emailed Manohar and received instructions for how the dependencies for tenants are configured so we are working on modifying those to get OVS installed correctly as a dependency.

# Next Steps
Development, development and troubleshooting. We need to get our prototype working soon with expo fast approaching.

-- Garrett