Project Description

Item API is a simple Spring Boot RESTful backend application that manages a collection of items using an in-memory data store (ArrayList).
It provides endpoints to add new items and retrieve items by ID.

This project demonstrates basic REST API development, input validation, and cloud deployment.

Technologies Used

Java
Spring Boot
Maven
REST API
Railway (Deployment) 

Item Model

Each item contains the following fields:
	id – Unique identifier
	name – Item name
	description – Item description 
	
* API Endpoints
1. Add Item

POST /items

Request Body

{
  "id": 1,
  "name": "Laptop",
  "description": "Gaming laptop"
} 

Response

{
  "id": 1,
  "name": "Laptop",
  "description": "Gaming laptop"
}

2. Get Item by ID

GET /items/{id}

Example:

GET /items/1


Response

{
  "id": 1,
  "name": "Laptop",
  "description": "Gaming laptop"
}

Deployment Link

The application is deployed on Railway and accessible at:

https://railway.com/invite/O39EjetkDuc  

Run application
mvn spring-boot:run


Application runs at:

http://localhost:8080
