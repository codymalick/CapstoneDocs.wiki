# Progress
We worked on the development of an OVS module for Ciao so we can get OVS GRE tunnels implemented. Cody and Matthew have been spearheading that while I have been troubleshooting issues with the multi machine deployment of Ciao. More on those below. As a workaround, and to help with development we are going to set up Ciao-down which is a single machine deployment of Ciao.

# Issues
Our deployment of Ciao on the 4 NUCs is not functioning correctly. We are unable to deploy new workloads which is preventing me from running gathering network performance statistics. When trying to run a workload the Ciao controller generates a 500 error: `{"error":{"code":500,"name":"Internal Server Error","message":"Unable to Launch Tenant CNCI"}}`. I dug into the source code and determined that this error message only occurs when [the CNCI does not have an IP address](https://github.com/01org/ciao/blob/6eb98ce70d8b923bcdcedf628d68dd36645f9b87/ciao-controller/command.go#L125).

I was lurking in the Ciao IRC channel when there was a discussion about moving CNCIs. One of the details of moving a CNCI is is that it has its IP address assigned by the underlying physical network. OSU's network will only assign IP addresses to machines with registered MAC address. This a a problem if we are going to be spinning up VMs on the fly. I have not confirmed this is the issue but it looks like a likely candidate. I emailed the Ciao developers and Tim Pepper gave me some tips for setting up more verbose error logging. I will be setting up more verbose logging and errors to try to determine if the CNCIs are not being assigned IPs, and to try to track down the root of the issue if that is not the problem.

# Next Steps
We are going to get ciao-down running so we can run and test ciao on one machine.
I will keep troubleshooting the multi machine deployment of ciao so we can gather performance metrics.