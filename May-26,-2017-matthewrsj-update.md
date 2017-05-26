### If you were to redo the project from Fall term, what would you tell yourself?

I would probably remind myself to test early and test exhaustively. Much of our early work was done in research, preparation, and setup. We found out halfway through Winter term that the specific technologies we were trying to integrate (Linux bridges and Open vSwitch GRE tunnels) were incompatible with each other due to the database nature of Open vSwitch. None of our research and proof-of-concepts with just Open vSwitch indicated this. If we had taken time early to test how our project would work with the exact combination of technologies we had to use, we could have caught our scope change earlier, possible Fall term instead of Winter term.

### What's the biggest skill you've learned?

At the beginning of this year I knew *very* little about networking, particularly software-defined networking. Because of this project I have gained experience with Open vSwitch and cloud orchestration technologies. I had to go from 0-60 in a relatively short amount of time (well, maybe 0-55).

### What skills do you see yourself using in the future?

I think Go programming will be pretty valuable in the future. It is a great new language that solves a lot of the security issues seen in C, while still providing that low-level control that makes C so attractive. I would like to do future projects using Go.

### What did you like about the project, and what did you not?

I loved when things worked, I did not love when they did not work...

Seriously though, it was great to trouble-shoot some of the issues we were having and see positive results. Honestly, Open vSwitch is not terribly complicated to use, but integration with Ciao was exceedingly complicated. I think our remaining error has to do with Ciao integration rather than Open vSwitch issues.

### What did you learn from your teammates?

I learned a ton about networking from Garrett. He came into this project with a much better understanding of things than I did, and he was able to correct many of my incorrect assumptions.

Cody has incredible organizational and people skills. He kept us on track for due dates and insisted on high quality for our written assignments. It is because of him our grades have been so high this year. Cody also is very knowledgeable in Golang, and served as a great human stack overflow when trying to remember go syntax.

### If you were the client for this project, would you be satisfied with the work done?

I would be satisfied considering the scope change of the project. When we had to implement both bridges and tunnels using Open vSwitch, it changed how much of Ciao we needed to integrate with. The integration was the hard part, not the actual bridge and tunnel creation.

### If your project were to be continued next year, what do you think needs to be working on?

There is still the issue of not being able to SSH into the instances that are created, so that needs to be addressed. Also, if feasible, converting the go execs to actual libovsdb API calls would be nice, but not necessary. I think the most important thing would be to complete our stretch goal. Originally our second goal, network measurements using NVGRE and VXLAN was moved to a stretch goal after our scope change.