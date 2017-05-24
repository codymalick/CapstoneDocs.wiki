# Final Post
> So long, and thanks for all the fish.

It's been quite the journey working on senior design over the past nine months. As a team, we've worked hard, learned a lot, and broadened our horizons in computer science. As this is my last blog post, here are important questions to answer:

- If you were to redo the project from Fall term, what would you tell yourself?

While we were quite good at researching and planning out the project, I would have told myself to do a proof of concept with Open vSwitch sooner than we did. More importantly, I would have told us to work with the Intel staff to get some help setting up our development environment. Due to the complex nature of developing a cloud orchestration system, we may have saved a couple weeks development time by getting help sooner.

- What's the biggest skill you've learned?

The biggest skill I've learned on this project is how software defined networking works. By understanding the purpose as well as how it is implemented in a real system, I can take that skill and apply it in future software projects I work on.

- What skills do you see yourself using in the future?

Outside of SDN, we learned quite a bit about working on a large Golang project. Go has become a language I use on personal projects, and have benefited quite a bit from picking up that skill alone. Other skills are project design (IEEE Design Papers), working with a real customer, and working through rough parts of the project with the customer to get desired results. 

- What did you like about the project, and what did you not?

I thoroughly enjoyed working with Matthew and Garrett, tackling *hard* problems while maintaining forward momentum. I feel that, given the learning curve of the project, that a good team can tackle any problem. 

As for dislike, we encountered quite a few setup issues at the beginning of winter term. That was the least exciting portion personally. 

- What did you learn from your teammates?

From Matthew, I learned to stay focused, and never give up as we worked on tough patches of the project. He provided great leadership through never giving up, and keeping a positive attitude.

From Garrett, I learned to consider the project in a broader scope than I usually do. While paired programming together, we worked through the large portions of Ciao's code base, and often Garrett would consider sections of code I did not. 

It's been a pleasure working with both of my teammates throughout the year. 

- If you were the client for this project, would you be satisfied with the work done?

I would be. Objectively, we have a bare bones prototype working. While this isn't quite where we wanted to be by the end of the year, we were able to learn the code base, the related technologies, the design paradigm, and produce a basic product. 

- If your project were to be continued next year, what do you think needs to be working on?

We implemented a somewhat hacky version of the prototype. We wrote the client by shelling out to command line to utilize Open vSwitch's command line utility, `ovs-vsctl`. While this is a workable solution, it is not optimal. Ideally, we could use a third party API and directly interface with the OVS management database. Next steps would be to research that approach, and replace our current implementation with that setup. 

Lastly, I would like to thank Rob and Manohar again for sponsoring and supporting the project. It has been a memorable experience, and I have grown immensely as software engineer because of it.

Ciao,

Cody