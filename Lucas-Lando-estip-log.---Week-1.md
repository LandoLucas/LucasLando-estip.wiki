During the project kick-off, comprised in this first week, the most critical decisions to create the building blocks of my professional insertion project have been made. Such decisions include choosing the project system, its vision, and architecture, developed below:


### Project system

During the class, two project modalities were presented: on-site and tutored.

The on-site alternative offers the student the option to choose a suitable project and develop it on his own with the aid of the course designated teacher, who acts as a project manager providing guidance and collaboration to sort the student's obstacles.
This alternative, correctly executed, guarantees the punctuality and desired quality of the project.

The second alternative is tutored, as it has always been up to now. The student must choose a project and tutor, who is going to be responsible to coach the project and represent the student. 
These kinds of projects are normally more challenging, interesting and independent, but their pitfall may be lack of discipline to meet a deadline, thus extending in length.


My decision is to develop my project under the 'on-site' system. The reasons to choose such method are mainly avoiding the common pitfalls of the tutored approach, seeking a smoother and more consistent path to be able to finalize it by the end of the semester.


### Project vision

The next crucial decision is the topic of the project itself.
The software I have chosen to develop is a production and delivery administrator (pada), whose aim is to provide management for a small business to make its production and delivery of goods more efficient. The system shall keep track of the business costs and margins, as well as the time required to produce a certain amount of goods. This last information will be key to help the user organize its daily routine and be able to estimate the maximum amount of goods he can produce and deliver for a specific date.
Many secondary features can be included, such as information of necessary raw materials (their cost, the consumption per goods, providers and prices), a customer agenda, graphs showing margins, goods sold per date grouped by categories, most sold goods, etc.
The project backlog will be produced the following week and it will be posted in a future log.

While this project vision aims for a generic system, it will be developed having in mind a real business case of a friend's business who produces and delivers gastronomic goods with a partner. 
Currently, these people are using simple Excel sheets to manage their business, keeping track of raw materials purchases, sales, clients, deliveries and history.
They will play the part as clients and the backlog will be composed and prioritized along with them.


### Project architecture

The high level overview of the architecture chosen for this project is the following:

* Java back-end server exposing a REST API via Apache CXF. 
* HTML5/bootstrap/Angular JS front-end server consuming REST services
* Persistence via Hibernate Java Framework
* Dependency injection and inversion of control using Java Spring Framework
* Project build lifecycle and dependency management with Maven

The back-end server will be built using a layer architecture of:
Rest services 
Service layer
Model
Persistence


## Environment set-up and end to end test

As part of this initial phase, the development environment was configured using this setup:

* The java back-end project, using maven and Apache CXF to expose a simple GET and POST service to create and retrieve a 'Product' entity. 
* The AngularJS front-end project, consuming those services successfully.

* A Git-hub repository: https://github.com/LucasLando/LucasLando-estip 
* A CI build server, Travis: https://travis-ci.org/LucasLando/LucasLando-estip 
* An issue tracking system, Git-hub built-in own issue tracking: https://github.com/LucasLando/LucasLando-estip/issues

These last 3 decisions were made seeking an "all-in-one" approach where all the tools were placed in one site instead of having all the resources scattered across multiple websites.