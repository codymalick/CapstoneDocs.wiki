# Progress

The docker issue was fixed and we were able to begin the Ciao deployment. We have been working through several issues, see below for details.

While Cody and I have been working on deployment, Garrett has been writing scripts to collect network performance data between nodes. He has made significant progress in parsing bandwidth data into csv format for graphical representation.

# Issues

This week we continued to work on the Ciao deployment via automated ansible playbooks. We encountered several issues from the start and have worked through them one by one. Issues included errors in the ansible playbooks regarding yaml parsing and fqdn configuration. This type of issue was resolved by hardcoding the playbooks for our specific setup. We are now seeing a certification error that we will be working on this weekend.

# Next Steps

Next steps are to finish the Ciao deployment and finish tooling for latency measurements.