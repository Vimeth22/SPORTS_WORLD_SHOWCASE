# SPORTS WORLD | Colombo 05

### Full-Stack Sports E-Commerce & Business Management Platform

![PHP](https://img.shields.io/badge/PHP-777BB4?style=for-the-badge&logo=php&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![Composer](https://img.shields.io/badge/Composer-885630?style=for-the-badge&logo=composer&logoColor=white)

---

## Project Overview

SPORTS WORLD is a full-stack e-commerce and business management platform designed for a sports retail business in Colombo, Sri Lanka.

The platform integrates a customer-facing online storefront with a centralized administrative management system, supporting the complete retail workflow from product discovery and order placement to inventory management, order fulfillment, and payment status tracking.

The application emphasizes maintainability, data integrity, credential protection, and a professional user experience.

## Application Demonstration

## Application Demonstration

Explore the complete SPORTS WORLD platform through a
video demonstration showcasing the customer-facing
storefront, administrative dashboard, inventory management,
checkout, and end-to-end order management workflow.

[![Watch Demo](https://img.shields.io/badge/Watch-Video_Demonstration-4285F4?style=for-the-badge&logo=googledrive&logoColor=white)](https://drive.google.com/file/d/1-OrifeA757ERyKjbLKk8A8VJ-zxiu2VN/view?usp=sharing)

## Core Features

### Customer-Facing Storefront

- Dynamic product catalog with sports and brand-based navigation.
- Product browsing, filtering, and detailed product information.
- Shopping cart with quantity and availability management.
- Checkout and order placement.
- Delivery and in-store pickup options.
- Customer order tracking.
- Promotional offers and product campaigns.
- Responsive and consistent user interface.

### Administrative Management System

- Administrative authentication and access control.
- Centralized business management dashboard.
- Product creation, modification, and deletion.
- Inventory and stock availability management.
- Sports, brand, and subcategory management.
- Customer order processing and fulfillment.
- Order and payment status management.
- Store pickup management.
- Promotional campaign management.
- Business activity and order summaries.

## Technology Stack

| Application Layer | Technologies |
|-------------------|--------------|
| Frontend | HTML5, CSS3, JavaScript |
| Backend | PHP |
| Database | MySQL |
| Database Connectivity | PHP Data Objects (PDO) |
| Email Integration | PHPMailer |
| Dependency Management | Composer |
| Version Control | Git |
| Repository Management | GitHub |

## System Architecture

The application separates presentation, business logic, and data persistence into distinct components to improve maintainability and organization.

```mermaid
flowchart TD
    A[Customer Storefront] --> C[PHP Application Layer]
    B[Administrative Dashboard] --> C

    C --> D[Authentication and Access Control]
    C --> E[Product and Inventory Management]
    C --> F[Order Processing]
    C --> G[Email Notification Module]

    D --> H[(MySQL Database)]
    E --> H
    F --> H

    G --> I[SMTP Email Service]
```

## Database Architecture

The relational database consists of 10 core tables supporting product management, inventory control, administrative authentication, and customer order processing.

| Database Entity | Purpose |
|-----------------|---------|
| admins | Administrative accounts |
| sports | Sports categories |
| brands | Product brands |
| sport_brands | Sport and brand relationships |
| subcategories | Product classification |
| products | Product catalog and inventory |
| product_images | Product image management |
| orders | Customer order records |
| order_items | Individual order line items |
| promotions | Promotional campaigns |

## Software Engineering Highlights

- Designed and implemented a full-stack application with separate customer and administrative interfaces.
- Developed relational database structures supporting interconnected business entities.
- Implemented transaction-based order processing to maintain database consistency.
- Integrated inventory validation and stock restoration during order cancellation.
- Developed structured order and payment status transition workflows.
- Organized reusable PHP components to improve code maintainability.
- Implemented environment-based configuration for sensitive credentials.
- Established database backup and restoration verification procedures.
- Managed application dependencies through Composer and version control through Git.

## Security and Data Integrity

The application incorporates several security and data management practices:

- Environment-based database and SMTP credential configuration.
- PDO prepared statements for database operations.
- Administrative authentication and authorization.
- Transaction-based database operations.
- Inventory availability validation.
- Controlled order and payment status transitions.
- Sensitive configuration and backup file exclusion from version control.
- Composer dependency security auditing.

## Quality Assurance

The project has undergone several technical verification procedures.

| Verification | Result |
|--------------|--------|
| PHP syntax validation | Passed across 35 PHP files |
| Database backup restoration | Successfully verified |
| Database schema validation | All 10 tables verified |
| Composer dependency audit | No known advisories detected at verification |
| Environment-based credential checks | Passed |
| Git repository synchronization | Successfully verified |

SMTP email authentication remains under configuration.

These checks represent targeted technical verification and do not constitute a comprehensive security audit.

## Application Screenshots

Professional screenshots of the following application modules will be added:

- Customer homepage
- Product catalog
- Shopping cart
- Checkout interface
- Order tracking
- Administrative dashboard
- Inventory management
- Order management
- Promotions management

## Repository Information

This repository serves as the official public portfolio showcase for the SPORTS WORLD application.

The original application source code, sensitive configuration files, and private business data are maintained separately and are not distributed through this public repository.

The showcase is intended to demonstrate the application's functionality, technical architecture, and software engineering implementation while maintaining business confidentiality.

## Developer

**Vimeth Jayawardana**

Full-Stack Software Engineer  
Master of Science in Computer Science  
Georgia State University

GitHub: [Vimeth22](https://github.com/Vimeth22)

---

### SPORTS WORLD | Colombo 05

*Full-Stack Development · E-Commerce · Business Management · Software Engineering*

Designed and developed by Vimeth Jayawardana.
