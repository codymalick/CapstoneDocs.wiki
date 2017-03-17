# Progress
This week we worked the poster quite a bit. We got that done and submitted to Kevin and Kirsten. We also made some more progress on integrating OVS into Ciao. Matthew found that we were missing step in setting up the bridge, having the OS allocate an IP address. Using a call to `ifconfig`, the OS will now properly allocate. 

We also found that a struct used internally by Ciao, `bridge`, is being used to track the state of the network internally. We were not using this object. We've made a small alteration to the struct by adding a `Mode` attribute. With that in place, we're working on switching over any appropriate areas to properly inform Ciao that a new bridge has been created by OVS.

# Issues
No issues this week!

# Next Steps
As we head into finals and spring break, the team will continue working towards getting a working prototype. I feel that we are quite close. 

Saint Patrick's Day!

Cody