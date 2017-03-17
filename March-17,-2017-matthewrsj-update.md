# Progress
This week we worked both on implementation and on creating a poster draft for the expo. We submitted the poster before the due date and switched our focus to implementation again.

I found an issue with our GRE tunnel creation code where we were not configuring the port properly with the IP address. A simple call to ifconfig configures the port.

Cody and Garrett found that we were not tracking bridge creation correctly in Ciao, causing Ciao to think that bridges were not created. They are working on this issue.

# Issues
Ciao builds successfully, but it fails to actually connect the nodes. This is our ongoing work.

# Next Steps
Continue to debug why Ciao is not connecting the nodes.