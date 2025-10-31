# BestestShop C4 Context Diagram

This diagram shows the system context for BestestShop e-commerce platform and its external integrations.

```mermaid
C4Context
    title System Context diagram for BestestShop E-commerce Platform
    
    Person(customers, "Customers", "End users who browse products, make purchases, and manage their accounts")
    Person(admins, "Administrators", "System administrators who manage products, orders, and the platform")
    Person(support, "Customer Support", "Staff who assist customers with orders and issues")
    
    System(bestestshop, "BestestShop", "E-commerce platform that provides online shopping capabilities, product catalog management, order processing, and customer management")
    
    System_Ext(oldrepsy, "OldRepSys", "Legacy reporting system for business analytics and reporting")
    System_Ext(payg9, "PayG9", "Payment gateway for processing transactions and managing payments")
    System_Ext(mystore, "MyStore", "Warehouse management system for inventory management and order fulfillment")
    
    Rel(customers, bestestshop, "Browse products, make purchases, manage accounts", "HTTPS")
    Rel(admins, bestestshop, "Manage products, orders, and platform", "HTTPS")
    Rel(support, bestestshop, "Assist customers, manage support cases", "HTTPS")
    
    Rel(bestestshop, oldrepsy, "Export sales and customer data", "CSV files (manual transfer)")
    Rel(bestestshop, payg9, "Process payments, validate transactions", "REST API / JSON over HTTPS")
    BiRel(bestestshop, mystore, "Inventory updates, order fulfillment events", "Event messaging")
    
    UpdateRelStyle(customers, bestestshop, $textColor="blue", $lineColor="blue")
    UpdateRelStyle(bestestshop, payg9, $textColor="green", $lineColor="green")
    UpdateRelStyle(bestestshop, mystore, $textColor="orange", $lineColor="orange")
    UpdateRelStyle(bestestshop, oldrepsy, $textColor="red", $lineColor="red")
    
    UpdateLayoutConfig($c4ShapeInRow="3", $c4BoundaryInRow="1")
```