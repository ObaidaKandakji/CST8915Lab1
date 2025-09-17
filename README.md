# CST8915Lab1

https://youtu.be/tYGDxp14oBA

# Service Explanations

## Order Service (Node.js)

The **Order Service** is in charge of handling customer orders when they come in from the front end. Its main job is to take order data from the Store Front and send it to a **RabbitMQ queue**, so other parts of the system can process the orders later. This makes the system more flexible because the front end doesn’t have to wait for everything to finish before responding to the user.

This service is built with **Node.js**, using **Express.js** to set up a small web server and **amqplib** to connect with RabbitMQ. It runs on port `3000` and provides a single endpoint: `POST /orders`. The Store Front calls this endpoint to send in an order. From there, the service puts the order into the RabbitMQ queue, where other services (like inventory or fulfillment) can pick it up and handle it asynchronously.

---

## Product Service (Rust)

The **Product Service** is responsible for providing product information, such as the product list or details that the customer sees when shopping. Instead of mixing this with order handling, it’s kept separate, which makes the system easier to manage and more efficient when lots of people are browsing products.

It’s written in **Rust** and uses the **Warp** framework along with the **Tokio** async runtime. Data is returned in **JSON** format using the serde_json library. The service runs on port `3030` and provides an API that the Store Front can call to get product information. For example, when the Store Front loads a page with available products, it sends an HTTP request to this service. By focusing only on product data, it keeps the system modular and fast.

---

## Store Front (Vue.js)

The **Store Front** is the part of the project that the user actually sees and interacts with. It’s a web app where customers can look at products and place orders. The main components, like `OrderForm.vue`, handle showing the product list and letting users submit an order.

This part is built with **Vue.js**, which is a JavaScript framework for building user interfaces. By default, it runs on port `8080`. The Store Front interacts with the backend services through simple API calls: it requests product data from the **Product Service** (`http://localhost:3030/products`) and sends new orders to the **Order Service** (`http://localhost:3000/orders`). When deployed to a VM, these URLs are updated to point to the VM’s public IP so the browser can reach the services. Overall, the Store Front ties the whole system together, acting as the link between the user and the backend.

