# Post Expo Summary.
This is the last blog post after expo.

### If you were to redo the project from Fall term, what would you tell yourself?
We had a big scope change because it was assumed that we could use Open vSwitch for just the tunnel endpoints.
I would warn past me that this is an issue. 
To generalize the advice I would say to spend more time initially on proofs of concept and make sure that what we think we can do lines up with what we can do.
We spent a lot of time researching and planning, but it would have been helpful to jump in with tools earlier and learn how they work and interact.

### What's the biggest skill you've learned?
I learned a lot about networking, and specifically how software defined networks work.
I know I will need networking knowledge for the job I have lined up after college, and working on this project gave me really good practical experience with software defined networks.

### What skills do you see yourself using in the future?
Networking, networking, and more networking!
I won't be focusing on networking, but as I said before I will need networking knowledge at my future job.

This was the first large project I have worked on in Go. I like the language and I plan on using it again for personal projects.

### What did you like about the project, and what did you not?
#### Liked
Working on big software projects is always interesting to me, and I'm glad we were working on a real world project with real applications. Go is a great language. Before working on Ciao I had only touched it briefly for a small personal project, working on a large Go project taught me a lot about how it works.
I have been interested in continuous integration and cloud management for a couple of years now so working on Ciao was great chance to get hands on development experience with cloud software.
Who you are working with can definitely make or break the project. Matthew and Cody were great to work with, and I would definitely team up with them again for other projects.

I wish we had known about the single machine dev environment from the start. It would have made getting going easier, and relieved some of the headaches we had with initial setup. There wasn't anything big I disliked about the project.

### What did you learn from your teammates?
Matthew was provided great leadership. I learned how to deal with scope change, and stay motivated when the project goes sideways like ours did with the scope change.

Cody has the most Go knowledge. We sat down together and did some pair programming which was very valuable.
I would have spent a lot more time on some of the code I wrote without his help.
He also has ruthless time management skills. He did an amazing job of keeping track of all of the due dates, and making sure we were on track.

### If you were the client for this project, would you be satisfied with the work done?
Yes, we had some big scope changes, but those were communicated with
our client. Getting Open vSwitch integrated into Ciao was the biggest
part of the project and we were largely successful at that.
### If your project were to be continued next year, what do you think needs to be working on?
We aimed for proof of concept and functionality first which means that there are a few places our code could be cleaned up. Some of the code we wrote is for lack of a better term, hacky. We are interacting with Open vSwitch using exec and the the OVS cli tools. That could be cleaned up and refactored.

We didn't hit all of our stretch goals. If someone else were to pick this up they should work on testing different tunneling protocols, and trying to get DPDK working.

### Closing Thoughts
I learned a ton on this project. It was very challenging at times, but I'm glad I chose it because it was a unique learning experience.
Matthew and Cody were great group mates, and I want to thank them for inviting me to work on the project with them.
I also want to thank Rob Nesius and Manohar Castelino, and Intel for sponsoring the project.
They were great work work with.
 
FIN,  
Garrett