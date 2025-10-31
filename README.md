# BestestShop C4 Architecture Documentation

This folder contains the complete C4 architecture documentation for the BestestShop e-commerce system.

## Files Structure

### 📋 System Documentation
- **`system-specification.md`** - Comprehensive system specification document that can be modified and used as basis for updating diagrams

### 🎯 C4 Diagrams
- **`c4-context-diagram.md`** - C4 Context diagram showing BestestShop and its external integrations
- **`c4-container-diagram.md`** - C4 Container diagram showing internal system structure and interactions

## System Overview

**BestestShop** is an e-commerce platform with the following key external integrations:

### External Systems
1. **OldRepSys** - Legacy reporting system (CSV file transfer)
2. **PayG9** - Payment gateway (REST API)
3. **MyStore** - Warehouse management system (Event messaging)

### Key Users
- **Customers** - Browse products, make purchases, manage accounts
- **Administrators** - Manage products, orders, and platform
- **Customer Support** - Assist customers with orders and issues

## C4 Diagram Hierarchy

### 1. Context Diagram (`c4-context-diagram.md`)
Shows the system in its environment with:
- External users (Customers, Administrators, Support)
- External systems (OldRepSys, PayG9, MyStore)
- High-level interactions and integration patterns

### 2. Container Diagram (`c4-container-diagram.md`)  
Shows the internal structure with:
- Web Application (Customer UI)
- Admin Dashboard (Administrative UI)
- API Gateway (Unified API access)
- Microservices (Order, Product, Customer, Payment, Reporting, Event Processing)
- Data stores (Main Database, Cache, Message Queue)
- External system connections

## Integration Patterns

| System | Integration Type | Method | Data Format |
|--------|------------------|--------|-------------|
| OldRepSys | File-based | Manual CSV transfer | CSV files |
| PayG9 | API-based | REST API calls | JSON over HTTPS |
| MyStore | Event-driven | Event messaging | Event messages |

## How to Use This Documentation

1. **Review** the `system-specification.md` for detailed system requirements
2. **Modify** the specification document as needed for your specific requirements
3. **Update** the C4 diagrams based on specification changes
4. **Preview** the diagrams using Mermaid preview functionality
5. **Validate** diagram syntax before sharing or documentation

## Updating Diagrams

To update the diagrams:
1. Edit the Mermaid code within the markdown files
2. Validate the syntax using Mermaid validation tools
3. Preview the updated diagrams to ensure proper rendering
4. Update the system specification if architecture changes

## Architecture Benefits

This C4 approach provides:
- **Clear visualization** of system boundaries and external dependencies
- **Structured documentation** that scales from high-level to detailed views  
- **Maintainable diagrams** that can evolve with the system
- **Shared understanding** across technical and business stakeholders