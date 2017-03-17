# Progress
This week we worked on the poster. We submitted our first draft with most of the information but no picture. Matthew has started commuting from Portland, so getting everyone together for a picture was not convenient this week. We will add one before the final poster submission is due.

We made more progress integrating the OVS bridges into Ciao. Cody and I looked into how the Bridge struct is used to create track bridges in Ciao and we are modifying it to have the option for OVS bridges.

```go
func NewBridge(id string, mode NetworkMode) (*Bridge, error) {
	bridge := &Bridge{}
	bridge.Link = &netlink.Bridge{}
	bridge.GlobalID = id //TODO: Add other parameters
	bridge.Mode = mode
	return bridge, nil
}
```

# Issues
We weren't all able to meet to get a picture for the poster.

# Next Steps
Finals are next week so we will be working on the progress reports.