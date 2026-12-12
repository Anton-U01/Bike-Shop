# Online Bike Shop

A web platform for selling bicycles and bicycle parts, with separate roles for customers and administrators.

## Table of Contents

- [Features](#features)
  - [User](#user)
  - [Administrator](#administrator)
  - [Scheduled Tasks](#scheduled-tasks)
  - [Localization](#localization)
- [Tech Stack](#tech-stack)
- [Reviews Service](#reviews-service)
- [Configuration](#configuration)
- [Getting Started](#getting-started)

## Features

Authentication and authorization are handled with **Spring Security**. There are two roles: **User** and **Administrator**.

### User

**Account**
- Register with valid data and log in to a personal profile
- View profile details and change the username
- View order history with details for each purchase (date, status, etc.)

**Browsing products**
- View all products, sorted by price (ascending or descending) or by relevance (newest or oldest)
- Filter products and search by name using keywords
- Add or remove products from the favorites list, available in the site navigation
- Open a product page with full details and leave a review

**Buying**
1. Choose **Buy** and select the desired quantity. The product is added to the cart.
2. In the cart, change the quantity, remove a product, or continue.
3. Enter delivery details: reuse the data from registration or provide new ones.
4. Pay on a page hosted by **Stripe** (bank card details).
5. After a successful payment, receive an order confirmation email with the order details.

### Administrator

**Products**
- Add new bikes and parts through a form
- Edit or delete existing products

**Orders**
- View all completed orders (paid by users) on the **Orders** page in the admin navigation
- Mark a processed and shipped order as delivered. The user automatically receives a delivery notification email.
- Archive orders after successful delivery

**Users**
- Add and remove user roles to control access rights
- Delete users from the system

### Scheduled Tasks

Two jobs run every day at 03:00:
- Archived orders older than 60 days are deleted.
- Products created more than 60 days ago are deleted.

### Localization

The interface is available in **English** and **Bulgarian**. Switch the language with the `lang` request parameter, e.g. `?lang=bg` or `?lang=en`.

## Tech Stack

- Java 17
- Spring Boot 3.3 (Web, Data JPA, Security, Validation, Mail)
- MySQL 8
- Thymeleaf with Spring Security extras
- ModelMapper
- Stripe Java SDK (payments)
- Gmail SMTP (email notifications)
- Gradle

## Reviews Service

Product reviews are handled by a separate REST service, which the shop calls at `http://localhost:8081` (set by `reviews.api.baseUrl` in `application.yml`):
[Reviews - Separate service with REST controller](https://github.com/Anton-U01/Reviews---Separate-service-with-Rest-Controller)

## Configuration

The application uses these environment variables:

| Variable | Description |
|---|---|
| `EMAIL` | A Gmail address used to send emails over SMTP |
| `APP_EMAIL_PASSWORD` | An app password generated for that Google account |
| `STRIPE_API_KEY` | Your Stripe secret key |
| `STRIPE_PUBLIC_KEY` | Your Stripe publishable key |

The database connection is set in `src/main/resources/application.yml`. By default it connects to a MySQL database named `bikeShop` on `localhost:3306` as `root`; change the username and password there to match your setup. The schema is created and updated automatically by Hibernate.

## Getting Started

**Prerequisites:** JDK 17, a running MySQL 8 server, and a Stripe account.

1. Clone the repository
   ```bash
   git clone https://github.com/Anton-U01/Bike-Shop.git
   cd Bike-Shop
   ```
2. Set the environment variables from the table above and the database credentials in `application.yml`.
3. Start the [reviews service](#reviews-service) on port `8081`.
4. Run the application
   ```bash
   ./gradlew bootRun
   ```
5. Open [http://localhost:8080](http://localhost:8080) in your browser.
