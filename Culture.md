# DevOps culture

#p An oversight point on DevOps is focusing on the tooling before understanding the concepts behind the intentions for that tooling. The tool generally is tentative to facilitate or solve the problems of a philosophy implementation. Before implementing any tooling would be much better principally for those who are starting this journey to understand what that tool is trying to solve and what concepts have been applied.

#pExample:
#pIn many places, the DevOps implementation relies on a person who will create an automated pipeline that will handle the entire lifecycle of an application. From the developer commit to the git branch to the production deployment. That's awesome is a well-made application of a few DevOps concepts. The problem generally is that only this person is allowed officially or unofficially.  This happens for many reasons such as the team or company structure or hierarchy or the segregation of duties because of security requirements. All this is understandable and it's okay to be applied if we keep in mind the main concepts of the DevOps culture and philosophy.

## So... What is this DevOps philosophy?

Let's start from the basics:
The main culture shift on DevOps is understanding how the traditional way of work in IT used to be.  In "The Phoenix Project: A Novel about IT, DevOps, and Helping Your Business Win" we are introduced to a traditional company set. You have a team or department for development and others for operations.  These departments have different goals and interests.  The development team's goals are to deploy their applications and changes as fast as possible to reach their end users. They were focused on releasing new functionalities but once they were released that was not their problem anymore until it was proven to be their responsibility. The operations teams were responsible for keeping the systems up and running and safe, so their goals were basically keeping infrastructure and systems stable.  Here comes the main issue the DevOps tries to solve.

## The wall of confusion:
As mentioned before we have development and operations with different goals.

Development wants to implement changes and new features to the end customers as fast as possible.
Operations want to keep the systems stable so every change is a possibility of breaking this stability.

The implementations often used the following process:
The development finishes working on their new feature or changes evaluates these changes and sends them to the operations team for implementation and when something goes wrong the operations teams send back these changes. This is called the "Wall of confusion" because generally, it was basically throwing these features through one wall.  And the first goal of DevOps is to destroy this wall.  DevOps does that by making the development and Operations work towards the same goals. Now everyone is responsible for the entire lifecycle of the applications and who wrote this application should be responsible for keeping it stable.

## Killing silos
 Silos are the major problem faced when you have a common goal for development and operations. As mentioned before if the development team is responsible for the entire lifecycle of your application it should be able to make decisions on the deployments and stability. As well if the operation is also responsible for the entire lifecycle of the operations it needs to be heard when something is not good for production.  So to keep the teams with the same goals and responsible for the entire lifecycle the DevOps' more efficient approach is to kill or reduce silos as possible. 
One of the key misconceptions on that is that to kill these silos DevOps give access to everyone and it creates security issues. That's not true.  DevOps provides visibility and a way for every member responsible for the application to introduce changes and gives all the necessary information to the teams to make the decisions about it.  This set of practices is understood better in the "3 ways".

## The 3 ways:


### First way
The first way is a practice from LEAN(It will be discussed further in detail) which states that your more important customer is the next on the stream of value that you are delivering and you should look to always deliver the best quality to this customer.  It means that you never will pass a known defect downstream on the chain. We can use this example from Toyota's manufacturing systems.
Let's suppose that you are mounting a car, you see that the main cage of the car has an issue when attaching some other piece for example to attach the car door. As per the first way in the moment that you notice that defect you will notify your team and take action on what needs to be done to solve that issue. As per the Toyota manufacturing system you could even stop the entire plant by pulling the "Andon chord".  We will discuss more about that on LEAN  but the key concept for the first way is that everyone is responsible for the stream of value and should keep this quality and not pass the problem to the next on the steam. The best way to achieve this is by giving the fast feedback about an implementation as possible and this is the main topic of the second way.

### Second way
As mentioned previously to deliver the best quality down the stream of value and not pass problems down you need to build awareness. This awareness is built by providing the fast feedback as possible. We have two main concepts here that we need to understand. Let's suppose that we have two main loops.
One is the fast feedback loop, imagining the Toyota system we will think that we will check if all the components on the piece that we are delivering and mounting on the car are working properly. We can imagine software as our unit tests and coding quality.  Our feedback loop should be delivered to the one implementing the changes so that the implementation fulfils our requirements as soon as possible. The person should not need to wait until the end of the process to know that needs to change something.   The second feedback loop is called continuous improvement is also an LEAN and agile concept where we focus on always improving our processes.  That means that you should always be looking to improve your processes.  A famous example of that is the Toyota approach, imagine that you have to add wheels to the cars on the factory floor. The wheel deposit is buildings away so every time that you run out of wheels it is required that someone request more wheels and the production line has to stop.  Following the continued improvements or "Kaizen" on Toyota Way you would look for ways to avoid unnecessary stops as for example making someone responsible for checking the amount of Wheels and resupplying before they end or making them available in a nearby building.  Thinking about software development would mean for example providing all the tests for the developers at the first stages of their pipelines. Or better create efficient CI/CD pipelines that run these feedback loops as code testing and integration tests in parallel so nobody will wait until the end of the pipeline to be aware of some defects.

### Third way

This approach implies that you should always be looking for learning and experimenting.  You should make the experimenting and learning part of the process and embrace them.  Also, this philosophy embraces failures treating the failures as opportunities to improve the reliability of the systems and process.  You create a culture of blamelessness and the ones introducing the failures are respected and listened to instead of punished.  This builds the mastery of the team skills and the product that your team is delivering. 

## So... The tolling is not important?

On the opposite, the tooling makes all the difference, thanks to the tooling wen can improve our process and make it visible and easy to everyone to understand.  Any DevOps tool can make a miracle on any organization once you start on that you accelerate everything and make easy for everyone. It is impressive how impactful CI/CD, Infra as code, configuration management and observability tools are. But if we understand what are ore goals we can make something more impressive. 

## What is the next to know about culture?

- [Calms](https://github.com/lmtrarbach/devops-guide/wiki/CALMS)
- [Lean](https://github.com/lmtrarbach/devops-guide/wiki/LEAN)
- [Kanban]
- [Scrum]  







