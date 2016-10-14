This is the first update for our project, so it will cover more than a week's worth of progress. First, a little background about our relationship with our client and how this project came to be...

## Background

Over the Summer, 2016, I worked as a Software Engineering Intern for the Advanced Systems Engineering (ASE) group within the Open Source Technology Center (OTC) that is in turn within the Software Services Group (SSG) at Intel. So I was a SEI in ASE in OTC in SSG at INTC. If you've ever worked at Intel that sentence doesn't offend you... or maybe it does, I guess that depends on your experience at Intel.

I had the good fortune to work with some of the smartest people I've ever met. In an effort to continue working with them and continue challenging myself, I wrote a proposal requesting my group sponsor a Senior Capstone Project. I was successful. Not only did they enthusiastically embrace the idea, but provided enough quality hardware to be successful and enough mentorship to get us off the ground.

## Progress

We have made some progress since being put on this project. A couple weeks ago we all traveled up to Hillsboro to meet with our clients, which turns out to include a couple Principal Engineers (PEs) who are miles more technical than us. During this meeting, one of the PEs was kind enough to spend an hour of his time explaining the more technical aspects of Ciao (I'm assuming I don't have to go into an explanation of our project here) and what they wanted us to do. Also during this meeting, we collaborated to write our problem statement due in this class. The next week we set up the hardware required to run Ciao in a cluster and began the process to register our hardware with the university so we could be granted IP addresses.

## Issues

Since then we have been trying to jump through various hoops to get ethernet access on the hardware. This has been a continuing battle that we expect to be resolved soon. We need internet to use git, remote updates of Ciao and Clear Linux, and remote access to the cluster. We need *wired* internet because Clear Linux is a datacenter OS, and therefore does not even package the common wifi setup tools, such as `iw`, `wifi-menu`, `wpa-supplicant`, etc. 

## Next Steps

The next step is to install the Clear Linux OS on the five Intel NUCs in the cluster. Once that has been done we can set up Ciao and take initial measurements as a baseline. This baseline will be recorded so we can take further measurements once we implement our new networking mode using OVS.

-- Matthew Johnson