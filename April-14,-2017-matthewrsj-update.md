# Progress

This week I identified a bug in our implementation that was creating internal ports with the same name as the external-facing GRE ports. This was causing the external port creation to fail and preventing workload instances from being successfully created. When this was resolved (along with a couple other minor issues), we were able to create instances using OVS networking. While this represented a success and an important step towards completion, we are still having issues. The instances are ping-able (well, the compute node is, the instances are on separate ports, and ports are not ping-able), but we are unable to ssh into them. This is obviously a pretty big problem.

Cody and Garrett moved the NUCs to Cody's apartment to attempt physical cluster setup without OSU network restrictions. Once the physical cluster is set up we can gather network metrics on the hardware. We also worked on the poster draft and had our group picture taken.

# Issues

Right now the main issue is a failure to connect the OVS bridge to the VNIC. The ovs-vswitchd logs indicate a netdev error, which I have been unable to root cause. The specific error is as follows:

```bash
2017-04-13T19:05:22.712Z|00016|netdev_linux|WARN|br_292563a7b4154e4482b8236b3f519783_172.16.0.024_8b8d08ab-6080-41b1-bf8d-f94316a5ad99_198.51.100.76: obtaining netdev stats via vport failed (Invalid argument)
```

Then I see a lot of `file not found` errors with the bridge name as the file name.

# Next Steps

Obviously, the next step is to figure out what the heck is going on with OVS here. We will also complete the poster and submit it Monday.
