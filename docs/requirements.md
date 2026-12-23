
# Smart Business Management System (SBMS)

## 1. Project Information

- **Project Name:** Smart Business Management System
- **Developer:** Rumeissa Abdul Razak
- **Version:** 1.0.0
- **Document Version:** 0.1
- **Status:** Requirements Analysis
- **Target Market:** Small and Medium Enterprises in Mozambique

## 2. Introduction

SBMS is a web-based business management system designed
to help small and medium-sized commercial enterprises
manage their daily operations efficiently.

## 3. Problem Statement

Many small businesses rely on manual processes and
spreadsheets to manage customers, suppliers, inventory
and sales.

These methods can lead to data inconsistencies,
operational errors and difficulties in decision-making.

## 4. Project Objectives

- Centralize business information.
- Automate inventory management.
- Improve sales management.
- Provide business performance indicators.
- Ensure secure access to business information.

## 5. Target Users

- Administrator
- Business Manager
- Sales Representative
- Warehouse Manager

## 6. Functional Requirements

| ID | Module | Description |
|---|---|---|
| RF01 | Authentication | User login and logout |
| RF02 | Users | Manage users and permissions |
| RF03 | Customers | Manage customer records |
| RF04 | Suppliers | Manage supplier records |
| RF05 | Categories | Manage product categories |
| RF06 | Products | Manage product information |
| RF07 | Inventory | Register stock movements |
| RF08 | Inventory | Consult stock availability |
| RF09 | Sales | Register sales transactions |
| RF10 | Sales | Automatically update stock |
| RF11 | Sales | Consult sales history |
| RF12 | Dashboard | Display business indicators |

## 7. Non-Functional Requirements

| ID | Category | Description |
|---|---|---|
| RNF01 | Security | Secure password hashing |
| RNF02 | Security | Role-based access control |
| RNF03 | Usability | Intuitive user interface |
| RNF04 | Performance | Common operations respond within 2 seconds under defined test conditions |
| RNF05 | Integrity | Prevent negative stock |
| RNF06 | Responsiveness | Support different screen sizes |
| RNF07 | Maintainability | Modular software architecture |
| RNF08 | Documentation | API and technical documentation |

## 8. Technology Stack

### Frontend
- React
- JavaScript
- HTML
- CSS

### Backend
- Java 25
- Spring Boot
- REST API
- Maven

### Database
- MySQL

### Development Tools
- Visual Studio Code
- Git
- GitHub
- Postman
- MySQL Workbench

## 9. Initial Project Scope

The first version will focus on customer management,
supplier management, products, inventory, sales,
authentication and a basic dashboard.

Advanced reporting, multiple warehouses and predictive
analytics will be considered in future versions.

## 10. Use Case Diagram

![SBMS Use Case Diagram](diagrams/use-case-diagram.png)

## 11. Class Diagram

![SBMS Class Diagram](diagrams/class-diagram.png)