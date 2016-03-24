During the startup of the project, comprised in this first week, the most critical decisions were made to create the building blocks of my professional insertion project. Such decisions include choosing the project system, its vision and arquitecture, developed below:


### Project system

During the class, two project modalities were presented: fully presential and tutor oriented.

The fully presential alternative offers the student the option to choose a project of challenge and interest accorded and develop it on his own with the aid of the course designated teacher, who acts as a project manager providing guidance and collaboration to resolve the student's obstacles.
This alternative, correctly executed, guarantees the project delivery on time and quality.

The remaining alternative is 'tutor guided', as it has always been up to this point. The student most choose a project and tutor who is responsible to present and couch the project. 
These kind of projects are normally more challenging, interesting and independent, but its pitfall may be lack of discipline to meet a deadline, thus extending in length.


My decision is to develop my project under the 'presential' system. The reasons to choose such method are mainly avoiding the common pitfalls of the tutored approach, seeking a smooth and consistent path to be able to finalize it by the end of the semester.


### Project vision

The next crucial desicion is the topic of the project itself.
The software I have chosen to develop is a production and delivery administrator (pada), whose aim is to provide management for a small business to make its production and delivery of goods more efficient. The system shall keep track of the business product costs and margins, as well as the time required to produce a certain amount of goods. This last information will be key to help the user organize its daily routine and be able to estimate the maximum amount of goods he can produce and deliver for a specific date.
Many secondary features can be included, such as information of necessary raw materials (their cost, the consumption per goods, providers and prices), a customer agenda, graphs showing margins, goods sold per date grouped by categories, most sold goods, etc.
The project backlog will be produced the following week and it will be posted in a future log.

While this project vision aims for a generic system, it will be developed having in mind a real business case of a friend's business who produces and delivers gastronomic goods with an associate. 
Currently, these people are using simple excels to manage their business where they keep track of raw materials purchases, sells, clients, deliveries and history.
They will play the part as clients and the backlog will be worked alonged with them and prioritized by them.


### Project architecture

The architecture chosen for this project is the following:

* Java back-end server exposing a REST api via Apache CXF. 
* HTML5/bootstrap/Angular JS front-end server consuming REST services
* Persistence via Hibernate Java Framework
* Dependency injection and invertion of control using Java Spring Framework
* Project build lifecicle and dependency management with Maven

The back-end server will be built using a layer architecture of:
Rest services 
Service layout
Model
Persistence

