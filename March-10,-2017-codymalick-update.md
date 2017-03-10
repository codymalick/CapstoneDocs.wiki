# Progress
This was a very good week for progress. After some discussion with the client, we found that it was acceptable to use the CLI (command line interface) for Open vSwitch directly. In contrast to using a third party library, this is straightforward and trivial to call from Go. With this new approach, we were able to replicate quite a bit of the work that had been done thus far in libovsdb with direct command line calls. 

Calling the CLI via go is easy. Here's an example of how we call the OVS command line interface:

```
func vsctlCmd(args []string) error {
	if _, err := exec.Command("ovs-vsctl", args...).Output(); err != nil {
		return err
	}

	return nil
}

func createOvsBridge(bridgeId string) error {
	// Example: ovs-vsctl add-br ovs-br1
	args := []string{"add-br", bridgeId}

	// Execute command
	if err := vsctlCmd(args); err != nil {
		return err
	}

	return nil
}
```

While it would be ideal to use an API, this method works well without providing unneccesary overhead to the project. We're implementing all the needed commands in Ciao, and are optomistic about getting a prototype working before end of term. Another advantage of this approach is that getting nvGRE and VxLan working are trivial. All it requires is setting a string in the command arguments. 

# Issues
I've had an issue with my development environment this week. Specifically that when I try to test the code new code, it isn't being properly copied to the test VM via ciao-down. I haven't run into this before, but I presume I'm doing something silly. I'll post an update on this once I have it fixed. 

# Next Steps
Moving into dead week, I'm confident of our ability to get a Ciao prototype working. I will be focusing on adding conditional logic where needed to get Ciao to call the new OVS functions we're written, rather than the GRE functions currently in place. Once this is done, Ciao will support Linux created bridges, as well as OVS created bridges. 

Cody