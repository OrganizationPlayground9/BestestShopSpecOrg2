# BestestShop C4 Container Diagram

This diagram shows the internal structure of BestestShop system and how its containers interact with external systems.

```mermaid
C4Container
    title Container diagram for BestestShop E-commerce Platform
    
    Person(customers, "Customers", "End users who browse products and make purchases")
    Person(admins, "Administrators", "System administrators who manage the platform")
    Person(support, "Customer Support", "Staff who assist customers")
    
    System_Ext(oldrepsy, "OldRepSys", "Legacy reporting system", $tags="external")
    System_Ext(payg9, "PayG9", "Payment gateway system", $tags="external")
    System_Ext(mystore, "MyStore", "Warehouse management system", $tags="external")
    
    Container_Boundary(c1, "BestestShop E-commerce Platform") {
        Container(web_app, "Web Application", "React/Angular/Vue.js", "Provides the user interface for customers to browse products, manage accounts, and place orders")
        Container(admin_app, "Admin Dashboard", "React/Angular/Vue.js", "Provides administrative interface for managing products, orders, and customers")
        Container(api_gateway, "API Gateway", "Node.js/Express or .NET Core", "Routes requests, handles authentication, and provides unified API access")
        Container(order_service, "Order Processing Service", "Node.js/Java/C#", "Handles order creation, validation, and processing workflows")
        Container(product_service, "Product Catalog Service", "Node.js/Java/C#", "Manages product information, inventory levels, and catalog operations")
        Container(customer_service, "Customer Management Service", "Node.js/Java/C#", "Handles customer registration, authentication, and profile management")
        Container(payment_service, "Payment Service", "Node.js/Java/C#", "Integrates with PayG9 and handles payment processing logic")
        Container(reporting_service, "Reporting Service", "Node.js/Java/C#", "Generates reports and exports data to OldRepSys")
        Container(event_service, "Event Processing Service", "Node.js/Java/C#", "Handles event-driven communication with MyStore warehouse system")
        ContainerDb(main_db, "Main Database", "PostgreSQL/MySQL", "Stores customer data, orders, products, and transactions")
        ContainerDb(cache, "Cache Layer", "Redis", "Caches frequently accessed data for improved performance")
        ContainerQueue(message_queue, "Message Queue", "RabbitMQ/Apache Kafka", "Handles asynchronous event processing and integration messaging")
    }
    
    Rel(customers, web_app, "Browse products, place orders", "HTTPS")
    Rel(admins, admin_app, "Manage products and orders", "HTTPS")
    Rel(support, admin_app, "Support customers", "HTTPS")
    
    Rel(web_app, api_gateway, "API calls", "JSON/HTTPS")
    Rel(admin_app, api_gateway, "API calls", "JSON/HTTPS")
    
    Rel(api_gateway, order_service, "Order operations", "HTTP/JSON")
    Rel(api_gateway, product_service, "Product operations", "HTTP/JSON")
    Rel(api_gateway, customer_service, "Customer operations", "HTTP/JSON")
    Rel(api_gateway, payment_service, "Payment operations", "HTTP/JSON")
    
    Rel(order_service, main_db, "Read/Write orders", "JDBC/SQL")
    Rel(product_service, main_db, "Read/Write products", "JDBC/SQL")
    Rel(customer_service, main_db, "Read/Write customers", "JDBC/SQL")
    Rel(payment_service, main_db, "Read/Write transactions", "JDBC/SQL")
    
    Rel(order_service, cache, "Cache order data", "Redis Protocol")
    Rel(product_service, cache, "Cache product data", "Redis Protocol")
    
    Rel(order_service, message_queue, "Publish order events", "AMQP/Kafka")
    Rel(event_service, message_queue, "Consume/Publish events", "AMQP/Kafka")
    
    Rel(payment_service, payg9, "Process payments", "REST API/JSON")
    Rel(event_service, mystore, "Inventory/Fulfillment events", "Event messaging")
    Rel_Back(mystore, event_service, "Inventory updates", "Event messaging")
    Rel(reporting_service, oldrepsy, "Export reports", "CSV file transfer")
    Rel(reporting_service, main_db, "Read business data", "JDBC/SQL")
    
    UpdateRelStyle(customers, web_app, $textColor="blue", $lineColor="blue")
    UpdateRelStyle(payment_service, payg9, $textColor="green", $lineColor="green")
    UpdateRelStyle(event_service, mystore, $textColor="orange", $lineColor="orange")
    UpdateRelStyle(reporting_service, oldrepsy, $textColor="red", $lineColor="red")
    
    UpdateLayoutConfig($c4ShapeInRow="4", $c4BoundaryInRow="1")
```