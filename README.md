# Business Management Project

A full-stack business management web application built with Spring Boot and Thymeleaf to streamline admin, user, product, and order operations for small-to-medium business workflows.

## Table of Contents

- [Introduction](#introduction)
- [Problem Statement](#problem-statement)
- [Objectives](#objectives)
- [Core Features](#core-features)
- [Tech Stack](#tech-stack)
- [System Workflow](#system-workflow)
- [Project Structure](#project-structure)
- [Setup and Installation](#setup-and-installation)
- [Configuration](#configuration)
- [How to Run](#how-to-run)
- [Application Outputs](#application-outputs)
- [Known Limitations](#known-limitations)
- [Future Enhancements](#future-enhancements)
- [Conclusion](#conclusion)

## Introduction

The **Business Management Project** is a web-based application designed to centralize daily business operations in one place.  
It provides modules for:

- Admin management
- User/customer management
- Product catalog management
- Product ordering and order tracking

The application uses a layered Spring Boot architecture with a MySQL database and server-rendered views using Thymeleaf.

## Problem Statement

Many small businesses rely on disconnected tools (manual records/spreadsheets), which causes:

- Inconsistent data entry
- Slow order processing
- Difficulty managing users/products centrally
- Poor visibility into day-to-day operations

This project solves that by providing a single, database-driven management platform.

## Objectives

- Build a centralized business management portal
- Support admin and user login workflows
- Enable CRUD operations for admins, users, and products
- Allow users to search and order products
- Persist all business data in a relational database
- Provide simple and usable web interfaces for operations

## Core Features

- **Authentication**
  - Admin login validation
  - User login validation

- **Admin Dashboard**
  - View and manage:
    - Admins
    - Users
    - Products
    - Orders

- **Product Management**
  - Add, update, delete products
  - Public products listing page

- **User Management**
  - Add, update, delete users

- **Order Flow**
  - Product search by name
  - Order placement with quantity
  - Total amount calculation
  - Order history display per user
  - Order success confirmation page

- **Error Handling**
  - Generic exception page for invalid/failed operations

## Tech Stack

### Languages

- **Java** (JDK 17+ compatible; currently tested on JDK 22)
- **HTML5**
- **CSS3**
- **JavaScript** (minimal usage on UI pages)

### Frameworks and Libraries

- **Spring Boot**
- **Spring MVC**
- **Spring Data JPA (Hibernate)**
- **Thymeleaf**
- **Bean Validation (`spring-boot-starter-validation`)**
- **Spring Boot DevTools**
- **Font Awesome** (icons)

### Database

- **MySQL**

### Build and Tooling

- **Maven**
- **Maven Wrapper (`mvnw`, `mvnw.cmd`)**
- **Embedded Tomcat** (provided by Spring Boot)

## System Workflow

1. User opens the application (`/home`).
2. User can browse products (`/products`) without logging in.
3. Admin logs in and manages users/admins/products from dashboard (`/admin/services`).
4. User logs in and searches product by name.
5. User places an order with quantity.
6. System calculates total amount and stores order in database.
7. User/admin can view resulting records in respective pages.

## Project Structure

```text
src/main/java/com/business/
├── controllers/        # Request handling (Home, Admin, Product, User, Order)
├── entities/           # JPA entities (Admin, User, Product, Orders)
├── repositories/       # Spring Data repository interfaces
├── services/           # Business/service layer
├── loginCredentials/   # Login DTO-like classes
└── BusinessProjectApplication.java

src/main/resources/
├── templates/          # Thymeleaf HTML templates
├── static/css/         # CSS files
└── application.properties
