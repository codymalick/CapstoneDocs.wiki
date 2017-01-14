# Progress
Over Christmas break Cody and I did some pre-work on the NUCs setting up our development environment and trying to get Ciao set up manually. We ran into some tough issues and communicated with the Intel team. The Intel team pointed us to a much more recently updated setup document that included automated deployment.

This week Garrett set up his development environment and we began to go through the automated deployment guide.  After a show-stopper for much of this week we were able to continue with the deployment steps. Once deployed we will do our initial network measurements for baseline performance.

# Issues
We ran into a show-stopper when Docker certification was broken in the latest version of Clear Linux (the target distribution). This was quickly fixed by the Clear development team and pushed external. We then had to remove the docker certification cache and everything worked fine again.

# Next Steps
Next steps are to finish the Ciao deployment then gather initial network measurements. Once that is done we can implement our solution and test again.