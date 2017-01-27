# Progress

This week we were successful in deploying Ciao and beginning implementation of Open vSwitch components. Garrett has begun working out network measurements for our initial benchmarks. Progress is being made.

# Issues
The first half of the week was spent debugging our Ciao deploy with members of the Ciao development team at Intel. After several email conversations and debug steps, we were advised to switch our operating system to Ubuntu because of various certification issues in Clear Linux. This, along with running from within a ciao-deploy docker container, fixed all of our issues. This has allowed us to move forward.

# Next Steps
The immediate next step is to finish collecting network statistics and implement Open vSwitch-created GRE tunnels in Ciao (in the ``gre.go`` file).