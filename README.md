# CS-230-Operating-Platforms
Software design and operating platform evaluation for The Gaming Room's Draw It or Lose It application.

## Portfolio Reflection

### Briefly summarize The Gaming Room client and their software requirements. Who was the client? What type of software did they want you to design? 
The Gaming Room wanted to expand its existing Android game, Draw It or Lose It, into a web-based application that could run across multiple operating platforms. The application needed to support multiple teams and players, assign unique identifiers, prevent duplicate game and team names, and maintain a single instance of the game service. 

### What did you do particularly well in developing this documentation? 
I think one of the things I did particularly well was evaluating the different operating platforms and explaining the reasoning behind my recommendations. Instead of simply recommending Linux, I considered factors like cost, scalability, security, performance, and resource management. I wanted to make sure my recommendations made sense from both a technical and business perspective. 

### What about the process of working through a design document did you find helpful when developing the code? 
Working through the design document helped me better understand what the application needed to accomplish before getting into the actual development. The domain model was especially helpful because it showed how the games, teams, and players related to one another. It also helped me understand how design patterns like Singleton and Iterator could be used to meet specific requirements rather than just being concepts discussed in class. 

### If you could choose one part of your work on these documents to revise, what would you pick? How would you improve it? 
If I could revise one part of my documentation, I would expand on the distributed systems and networks section. I think including a visual diagram showing how client devices, application servers, databases, and cloud storage communicate would make the proposed architecture easier to understand. This would be especially useful when explaining the design to someone who may not have a technical background. 

### How did you interpret the user's needs and implement them into your software design? Why is it so important to consider the user's needs when designing?
I approached the design by using the client's requirements as the foundation for my decisions. Designing the application to be web-based addressed the need for accessibility across different platforms, while using design patterns helped manage game instances and maintain consistency. I think considering the user's needs is one of the most important parts of software design because even if an application works well technically, it doesn't necessarily mean it's meeting the needs of the people using it. 

### How did you approach designing software? What techniques or strategies would you use in the future to analyze and design a similar software application?
My approach was to break down the client's requirements into smaller, more manageable parts and evaluate the available technologies before making any recommendations. I considered the advantages and limitations of each option and how they would affect the overall application. Moving forward, I would continue using UML diagrams, object-oriented programming principles, design patterns, and platform evaluations to guide my decisions. I would also make sure to consider security and scalability early in the process rather than trying to address them later. 