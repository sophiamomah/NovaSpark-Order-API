# NovaSpark Order API

## Overview

The NovaSpark Order API is an event-driven order processing system built using AWS and Pulumi. The application allows users to submit orders through an API, process them asynchronously using SQS and Lambda, and store them in DynamoDB.

## Demo:
https://drexel.zoom.us/clips/share/yt5fsmkqTgeycrH1tQg0zA

## Architecture

The system uses the following AWS services:

* API Gateway (HTTP API)
* Orders Lambda
* SQS Queue
* Processor Lambda
* DynamoDB

### Request Flow

```text
Client → API Gateway → Orders Lambda → SQS Queue → Processor Lambda → DynamoDB
```

## Features

* Submit new orders using `POST /orders`
* Retrieve an order using `GET /orders/{id}`
* Retrieve all orders using `GET /orders`
* Filter orders by customer using `GET /orders?customer_id=<id>`
* Asynchronous order processing with SQS
* Order storage with DynamoDB

## Postman Collection

The Postman collection can be found in the root directory of this repository:

postman_collection.json

Import the collection into Postman and set the api_url environment variable to the orders_url output from Pulumi.

## API Routes

### Create Order

```http
POST /orders
```

### Get Order by ID

```http
GET /orders/{id}
```

### Get All Orders

```http
GET /orders
```

### Get Orders by Customer

```http
GET /orders?customer_id=cust-001
```

## Deployment

Install dependencies:

```bash
pip install -r requirements.txt
```

Deploy the infrastructure:

```bash
pulumi up
```

View stack outputs:

```bash
pulumi stack output
```

Destroy all resources:

```bash
pulumi destroy
```

## Project Structure

```text
project/
├── __main__.py
├── requirements.txt
├── orders/
│   └── handler.py
├── processor/
│   └── handler.py
└── README.md
```

## Notes

This project was developed for CS 545: Cloud Native Platform Engineering. The system demonstrates an event-driven cloud-native architecture using API Gateway, Lambda, SQS, and DynamoDB.
