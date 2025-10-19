# Airline Booking Management System

> This is a **high-level overview** of the Airline Booking Management System.  
> Detailed documentation, setup instructions, and code are available in each service repository (links below).

---

## Overview

This system follows a **microservice architecture**, where each service handles a distinct business capability.  
Services communicate through **REST APIs** and **RabbitMQ** for asynchronous messaging.

The project is built with **React**, **Node.js**, **Express**, **MySQL**, and **RabbitMQ**.

---

## System Diagram

```text
        Frontend (React)
             |
             ▼
       API Gateway
             |
     ┌──────────────┐
     ▼             ▼
  Airplane     Booking
   Service      Service
                   |
                   ▼
               RabbitMQ
                   |
                   ▼
            Notification Service

```

---

## Microservices

| Service | Role | Repository |
|:--------|:------|:-----------|
| **Airplane Service** | Flight & route management | 🔗 [Repo](https://github.com/manishbobburi/airplane-service.git) |
| **Booking Service** | Booking & seat management | 🔗 [Repo](https://github.com/manishbobburi/booking-service) |
| **API Gateway** | Central entry point, routing & auth | 🔗 [Repo](https://github.com/manishbobburi/api-gateway) |
| **Notification Service** | Sends async notifications | 🔗 [Repo](https://github.com/manishbobburi/notification-service) |

---

## Repository Navigation

- [Frontend Repository](https://github.com/manishbobburi/airlinebooking-client)
- [API Gateway Repository](https://github.com/manishbobburi/api-gateway)
- [Airplane Service Repository](https://github.com/manishbobburi/airplane-service)
- [Booking Service Repository](https://github.com/manishbobburi/booking-service)
- [Notification Service Repository](https://github.com/manishbobburi/notification-service)

---

## Developer

**[Manish Bobburi]**  
Computer Science Student | Full-Stack Developer  
[Email](mailto:manishbobburi@icloud.com) • [LinkedIn](https://www.linkedin.com/in/manishbobburi/) • [GitHub](https://github.com/manishbobburi/)

---

⚠️ **Note:** This is an **overview repo**. Detailed docs and setup instructions are available in each service repository.
