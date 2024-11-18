# Web App for flight bookings

## Architectural decisions

For this project I use no frameworks on Backend as the goal here is to acquire a deeper understanding of the Java programming language as for the frontend, I'll use Angular for the Customer app and React for the Employee app and MySQL will be used for the database.
A future version with frameworks will be created eventually.

The app is implemented using a microservice architecture. There will be for all intents and purposes 2 different client-side apps utilizing the same servers.

1 app for the customers willing to book/purchase a flight
1 app for the employees of the company so that they can monitor everything else

By doing this, we get multiple advantages:
* Reduce the potential amount of data that needs to be loaded at any given time by the client. Although this can be handled by lazy loading, I thing that having physically 2 different client apps is better for this purpose if it is possible to separate the app in this way.
* More secure since a random user online will have a harder time accessing certain information or parts of the web app. In addition, the client side can be made readily available from outside the company but the employee app could be setup in such a way that it can only be accessed via company recognized WiFi for example.
* Ease of development and deployment as there are 2 different apps, the logic to build them is easier to follow and is less convoluted. We can therefor have a more stable system.

The main disadvantage is that there ends up being more code to write which can slow down development but long term, the system is easier to maintain in my opinion.

The java programming style followed for this project is available at this link https://google.github.io/styleguide/javaguide.html

In addition to these 2 frontend apps, we will also have the following sections:
1. The **database** will made up of the following tables:
* A table containing customer data(name, city of origin, destination, date of flight, flight booked, class picked, amount of luggage, cost for ticket, cost for luggage, total cost, booking completed?, 14 days price blocking purchased?)
* A table containing flight data (cancelled, rescheduled, airline, ticket costs(for economy, premium, business classes), date, length of flight, city of origin destination, amount of luggage per person and cost for extra luggage, available seats in economy, premium, business classes)

2. The **backend** will be made up of the following microservices:
* Gate microservice: All client-to-server and microservice-to-microservice requests and responses will pass through this service and will be directed where appropriate. This will also make it easier to handle security afterwards and ensure lose coupling between the different parts
* Customer microservice: This will handle requests and serve the customers' client-side app
* Flight microservice: This will handle requests and serve the customers' and employees' client-side apps
* Employee microservice: This will handle requests and serve the employees' client-side app
* Data Access microservice: This will handle data access by the various microservices. I originally intended to add Data Access Objects to each microservice but given that the employees would have to access the same data as the customers and since I dont want the different services to communicate directly for safety reasons, I would have had to add the same code in the DAO from the customer and flight microservices in a DAO written for the employee microservice which is to much code to duplicate. Another solution would have been to pass through the Gate microservice (which was my original solution) but this would have been too slow.

Security features will be added at the end once the app is functional.
![systemdesign drawio](https://github.com/user-attachments/assets/41708e49-a325-4275-a86e-b78035139fca)

Employees database not included because this app is supposed to handle the just the services offered by the client company and not its associates. Although such a table could be useful for authorization and authentication, I didn't think it necessary to include it at this point of the development. The lose coupling makes it easy to ad such a resource in the future without having to change much (if anything) about the system.

## Structure of the various components

### 1. Databases Architecture
For this simple project, the database will consist in 2 schemas. Each with only one table for now. The tables will be the ones mentioned above and have the structure already defined. In addition to this, the customer table will have one more column containing the id of the flights will act as foreign key.

### 2. Microservices Architecture
All microservices with the exception of the **Gate service** will have the following architecture.


![systemdesign drawio](https://github.com/user-attachments/assets/6be54130-f8dd-4813-88b4-03bfec64a7e5)


Each microservice will have:
* A controller object to interact with the Gate microservice and the services of this microservice
* A service object to handle all interactions with the DAO
* A Data Access Object (DAO) to connect with the data base and implement queries to filter the DB if necessary
* A Data Transfer Object (DTO) this will be the blueprint for the objects that will be passed to and received from the Frontend and


### 3. Gate Microservice Architecture
![systemdesign drawio](https://github.com/user-attachments/assets/0aaf5fdf-0ffa-4b3e-b4b8-bae902dbdd55)

### 4. Data Access Microservice Architecture
![systemdesign drawio](https://github.com/user-attachments/assets/7a1cea2c-04ae-4031-b589-82477263d6ef)

### 5. Client-side Architecture
![systemdesign drawio](https://github.com/user-attachments/assets/f120e21f-1c17-434a-a850-c396509785fd)

This architecture will be built and designed according to how the various parts are supposed to be implemented and communicate with one another in the respective frameworks used for the different apps.
