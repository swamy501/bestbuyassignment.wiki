# Order Management Service with CRUD Operations
This app deals about the order management service API. Each CRUD operation will get an URL to access the appropriate service and details about API provided below. Application has been implemented as a simple microservice with CRUD operations which can be scaled up horizontally. App is very simple not considered any configuration management services, Naming services or Loading balance features into it.

### Ports 
***
**Application** = Order Management Service  
**Ports**      =5001,5002...

### URLs
(SNo & Operation Name & URL)  
**1** - **Get List of Orders** - http://localhost:5001/orders  
**2** - **Get Order by Id**    - http://localhost:5001/order/1234584  
**3** - **Update Order By Id** - http://localhost:5001/order/1234584  
**4** - **Delete Order By Id** - http://localhost:5001/order/1234584  
**5** - **Add new Order**      - http://localhost:5001/order  
**6** - **Health Check**       - http://localhost:5001/healthcheck  

### Request & Response Objects of API URLs
All these API refers URLs section and indicated with SNo and provides Request & Response Objects.

### 5 
***
**Method** = Post  
**Request Headers** = Content-Type=application/json  
**Request Body**    
       {
        "itemName": "GooglePixel",
        "itemDescription": "Pixels space",
        "itemPrice": 900,
        "quantity":1
       }  
**Response Header**: application/json  
**Response Body**  
        {  
        "itemName": "GooglePixel",
        "itemDescription": "Pixels space",
        "itemPrice": 900,
        "quantity":1
        "Id": ObjectId('2354657687')
       }  


### 1
***
**Method** = Get  
**Response Header**: application/json  
**Response Body**  
        [{
        "itemName": "GooglePixel",
        "itemDescription": "Pixels space",
        "itemPrice": 900,
        "quantity":1
        "Id": ObjectId('2354657687')
       },
       {
        "_id" : ObjectId("5d4d8dc17d32431b24e8e14c"),
        "itemName" : "Laptop",
        "itemDescription" : "HP i5 Processor",
        "itemPrice" : "700",
        "quantity" : 1,
     }]  


### 2
***
**Method** = GET  
**URL PathVariable** = Id  
**Response Header**: application/json  
**Response Body**  
        {  
        "itemName": "GooglePixel",
        "itemDescription": "Pixels space",
        "itemPrice": 900,
        "quantity":1
        "Id": ObjectId('2354657687')
       }  

### 3
***
**Method** = PUT  
**URL PathVariable** = Id  
**Request Headers** = Content-Type=application/json  
**Request Body**    
       {
        "itemName": "GooglePixel",
        "itemDescription": "Pixels space",
        "itemPrice": 900,
        "quantity":1
       }   
**Response Header**: application/json  
**Response Body**  
        {  
        "itemName": "GooglePixel",
        "itemDescription": "Pixels space",
        "itemPrice": 900,
        "quantity":1
        "Id": ObjectId('2354657687')
       }  


### 4
***
**Method** = DELETE  
**URL PathVariable** = Id  
**Response Header**: application/json  
**Response Body**  
        {  
        "Success": true
       }  

### Install & Run App 
***
* Download code & compile code using maven
* Run Application using Spring Boot 
* Note that Application properties hard coded the port to 5001

### Pre-requisite (Windows)
***
* Install mongoDB
* Start MongoDB server using below command
  >> bin\mongod.exe --storageEngine=mmapv1 --dbpath data\db  (32-bit)
  >> bin\mongod.exe --dbpath data\db  (64-bit)
* If required MongoClient Shell
  >>bin\mongo.exe 
* Note on both command , navigate to MongoDB installation folder


### Diagram
![Architecture Diagram](https://github.com/swamy501/bestbuyassignment/blob/master/Diagram.JPG)

  



