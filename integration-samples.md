# BestestShop Integration Samples

This document contains sample JSON structures for the external system integrations used by BestestShop.

## PayG9 Payment Gateway - REST API Integration

### POST /api/v1/payments/process

Sample request for processing a payment through PayG9:

```json
{
  "transactionId": "BSS-2025-10-30-001234",
  "merchantId": "BESTESTSHOP_MERCHANT_001",
  "amount": {
    "value": 149.99,
    "currency": "USD"
  },
  "customer": {
    "customerId": "CUST-789012",
    "email": "customer@example.com",
    "firstName": "John",
    "lastName": "Doe",
    "phone": "+1-555-0123"
  },
  "paymentMethod": {
    "type": "CREDIT_CARD",
    "cardNumber": "4111111111111111",
    "expiryMonth": "12",
    "expiryYear": "2027",
    "cvv": "123",
    "cardholderName": "John Doe"
  },
  "billingAddress": {
    "street": "123 Main Street",
    "city": "Anytown",
    "state": "CA",
    "postalCode": "90210",
    "country": "US"
  },
  "orderDetails": {
    "orderId": "ORDER-2025-10-30-5678",
    "description": "BestestShop Purchase - 2 items",
    "items": [
      {
        "productId": "PROD-001",
        "name": "Premium Headphones",
        "quantity": 1,
        "unitPrice": 99.99
      },
      {
        "productId": "PROD-002",
        "name": "Wireless Mouse",
        "quantity": 1,
        "unitPrice": 49.99
      }
    ]
  },
  "metadata": {
    "source": "web",
    "userAgent": "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36",
    "ipAddress": "192.168.1.100",
    "sessionId": "sess_abc123def456"
  },
  "settings": {
    "capture": true,
    "notificationUrl": "https://bestestshop.com/webhooks/payg9/payment-status",
    "returnUrl": "https://bestestshop.com/order/confirmation",
    "cancelUrl": "https://bestestshop.com/checkout/cancel"
  }
}
```

### Sample PayG9 Response

```json
{
  "transactionId": "BSS-2025-10-30-001234",
  "payg9TransactionId": "PG9-TXN-789123456",
  "status": "APPROVED",
  "responseCode": "00",
  "responseMessage": "Transaction approved",
  "amount": {
    "value": 149.99,
    "currency": "USD"
  },
  "authorizationCode": "AUTH123456",
  "timestamp": "2025-10-30T14:30:25.123Z",
  "paymentMethod": {
    "type": "CREDIT_CARD",
    "last4Digits": "1111",
    "cardBrand": "VISA",
    "cardType": "CREDIT"
  },
  "fees": {
    "processingFee": 4.35,
    "currency": "USD"
  },
  "riskScore": 15,
  "avsResult": "Y",
  "cvvResult": "M"
}
```

## MyStore Warehouse System - Event Messaging Integration

### Inventory Change Event (Inbound to BestestShop)

Event published by MyStore when inventory levels change:

```json
{
  "eventId": "evt_inv_20251030_143025_001",
  "eventType": "inventory.updated",
  "eventVersion": "1.2",
  "source": "mystore.warehouse.system",
  "timestamp": "2025-10-30T14:30:25.456Z",
  "correlationId": "corr_inv_update_789",
  "data": {
    "warehouseId": "WH-CENTRAL-001",
    "warehouseName": "Central Distribution Center",
    "location": {
      "city": "Atlanta",
      "state": "GA",
      "country": "US"
    },
    "inventoryChanges": [
      {
        "productId": "PROD-001",
        "sku": "HEADPHONES-PREM-BLK",
        "productName": "Premium Headphones - Black",
        "previousQuantity": 150,
        "newQuantity": 142,
        "quantityChange": -8,
        "changeReason": "SOLD",
        "reservedQuantity": 5,
        "availableQuantity": 137,
        "reorderLevel": 20,
        "reorderQuantity": 100,
        "lastUpdated": "2025-10-30T14:30:25.456Z"
      },
      {
        "productId": "PROD-002",
        "sku": "MOUSE-WIRELESS-WHT",
        "productName": "Wireless Mouse - White",
        "previousQuantity": 89,
        "newQuantity": 250,
        "quantityChange": 161,
        "changeReason": "RESTOCKED",
        "reservedQuantity": 12,
        "availableQuantity": 238,
        "reorderLevel": 15,
        "reorderQuantity": 200,
        "lastUpdated": "2025-10-30T14:30:25.456Z"
      }
    ],
    "batchId": "BATCH-INV-20251030-14",
    "processedBy": "system_auto_update"
  },
  "metadata": {
    "triggeredBy": "scheduled_inventory_sync",
    "priority": "normal",
    "retryCount": 0,
    "maxRetries": 3
  }
}
```

### Order Fulfillment Event (Outbound from BestestShop)

Event published by BestestShop to MyStore when an order needs fulfillment:

```json
{
  "eventId": "evt_order_20251030_143100_002",
  "eventType": "order.fulfillment.requested",
  "eventVersion": "1.1",
  "source": "bestestshop.order.service",
  "timestamp": "2025-10-30T14:31:00.789Z",
  "correlationId": "corr_order_ORDER-2025-10-30-5678",
  "data": {
    "orderId": "ORDER-2025-10-30-5678",
    "customerId": "CUST-789012",
    "orderDate": "2025-10-30T14:25:15.000Z",
    "priority": "STANDARD",
    "fulfillmentType": "SHIP_TO_CUSTOMER",
    "shippingAddress": {
      "recipientName": "John Doe",
      "street": "123 Main Street",
      "city": "Anytown",
      "state": "CA",
      "postalCode": "90210",
      "country": "US",
      "phone": "+1-555-0123"
    },
    "items": [
      {
        "orderItemId": "OI-001",
        "productId": "PROD-001",
        "sku": "HEADPHONES-PREM-BLK",
        "productName": "Premium Headphones - Black",
        "quantity": 1,
        "unitPrice": 99.99,
        "totalPrice": 99.99
      },
      {
        "orderItemId": "OI-002",
        "productId": "PROD-002",
        "sku": "MOUSE-WIRELESS-WHT",
        "productName": "Wireless Mouse - White",
        "quantity": 1,
        "unitPrice": 49.99,
        "totalPrice": 49.99
      }
    ],
    "totals": {
      "subtotal": 149.98,
      "tax": 12.00,
      "shipping": 9.99,
      "total": 171.97
    },
    "shippingMethod": {
      "method": "STANDARD",
      "carrier": "UPS",
      "estimatedDelivery": "2025-11-02",
      "serviceLevel": "GROUND"
    },
    "specialInstructions": "Handle with care - electronics",
    "requestedShipDate": "2025-10-31"
  },
  "metadata": {
    "triggeredBy": "payment_confirmed",
    "priority": "normal",
    "retryCount": 0,
    "maxRetries": 3,
    "paymentTransactionId": "BSS-2025-10-30-001234"
  }
}
```

### Stock Reservation Event (Outbound from BestestShop)

Event published by BestestShop to MyStore to reserve inventory during checkout:

```json
{
  "eventId": "evt_reserve_20251030_142800_003",
  "eventType": "inventory.reservation.requested",
  "eventVersion": "1.0",
  "source": "bestestshop.checkout.service",
  "timestamp": "2025-10-30T14:28:00.123Z",
  "correlationId": "corr_reserve_CART-session-abc123",
  "data": {
    "reservationId": "RES-2025-10-30-001",
    "customerId": "CUST-789012",
    "sessionId": "sess_abc123def456",
    "cartId": "CART-session-abc123",
    "expirationTime": "2025-10-30T14:58:00.123Z",
    "items": [
      {
        "productId": "PROD-001",
        "sku": "HEADPHONES-PREM-BLK",
        "quantity": 1,
        "warehouseId": "WH-CENTRAL-001"
      },
      {
        "productId": "PROD-002",
        "sku": "MOUSE-WIRELESS-WHT",
        "quantity": 1,
        "warehouseId": "WH-CENTRAL-001"
      }
    ],
    "reservationType": "CHECKOUT",
    "requestedBy": "checkout_process",
    "autoRelease": true,
    "reservationDurationMinutes": 30
  },
  "metadata": {
    "triggeredBy": "checkout_initiated",
    "priority": "high",
    "retryCount": 0,
    "maxRetries": 3
  }
}
```

## Integration Notes

### PayG9 REST API
- **Authentication**: Bearer token or API key in headers
- **Content-Type**: `application/json`
- **Timeout**: 30 seconds recommended
- **Retry Logic**: Implement exponential backoff for failed requests
- **Webhook Support**: PayG9 sends payment status updates to notification URL

### MyStore Event Messaging
- **Message Format**: JSON with CloudEvents specification compliance
- **Delivery**: At-least-once delivery guarantee
- **Ordering**: Events may arrive out of order, use timestamp for sequencing  
- **Idempotency**: Handle duplicate events using eventId
- **Dead Letter Queue**: Failed events are moved to DLQ after max retries

### Error Handling

#### PayG9 API Errors
```json
{
  "error": {
    "code": "INSUFFICIENT_FUNDS",
    "message": "The payment method has insufficient funds",
    "transactionId": "BSS-2025-10-30-001234",
    "timestamp": "2025-10-30T14:30:25.789Z"
  }
}
```

#### MyStore Event Processing Errors
```json
{
  "eventId": "evt_error_20251030_143200_004",
  "eventType": "system.error",
  "source": "mystore.inventory.service",
  "timestamp": "2025-10-30T14:32:00.456Z",
  "data": {
    "originalEventId": "evt_order_20251030_143100_002",
    "errorCode": "INSUFFICIENT_INVENTORY",
    "errorMessage": "Not enough inventory available for PROD-001",
    "retryable": false
  }
}
```