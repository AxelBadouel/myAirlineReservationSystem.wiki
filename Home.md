# Web App for flight bookings

## Architectural decisions

For this project I use no frameworks as the goal here is to acquire a deeper understanding of the programming languages. MySQL for the database, Java for the backend and HTML, CSS, JavaScript for the frontend.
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
* Gate service: All client-to-server and service-to-service requests and responses will pass through this service and will be directed where appropriate. This will also make it easier to handle security afterwards and ensure lose coupling between the different parts
* Customer service: to handle requests and serve the customers' client-side app
* Flight service: to handle requests and serve the customers' and employees' client-side apps
* Employee service: to handle requests and serve the employees' client-side app

Security features will be added at the end once the app is functional.
![systemdesign drawio](https://github.com/user-attachments/assets/89811fb7-28bb-46b5-9191-f3ae76ef7cba)

Employees database not included because this app is supposed to handle the just the services offered by the client company and not its associates. Although such a table could be useful for authorization and authentication, I didn't think it necessary to include it at this point of the development. The lose coupling makes it easy to ad such a resource in the future without having to change much (if anything) about the system.

## Structure of the various components

### 1. Customer database
The various elements of the table are already listed in the previous section. A column containing the id of the flights will act as foreign key.

### 2. Flights database
The various elements of the table are already listed in the previous section

### 3. Customer service

### 4. Flight service

### 5. Employee service

### 6. Gate service

### 7. Customer client-side

### 8. Employee client-side
