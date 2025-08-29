
## Order event
```
{
  "EventId": "a8d8f8a8-4b4c-4a8e-8f8a-8d8a8a8a8a8a",
  "EventType": "OrderCreated",
  "Timestamp": "2024-08-21T10:30:00Z",
  "Version": "1.0",
  "Data": {
    "OrderId": "ORD-12345",
    "CustomerId": "CUST-67890",
    "OrderDate": "2024-08-21T10:28:55Z",
    "TotalAmount": 199.99,
    "Currency": "USD",
    "Items": [
      {
        "ProductId": "PROD-A1B2",
        "ProductName": "Wireless Mouse",
        "Quantity": 1,
        "UnitPrice": 49.99
      },
      {
        "ProductId": "PROD-C3D4",
        "ProductName": "Mechanical Keyboard",
        "Quantity": 1,
        "UnitPrice": 150.00
      }
    ],
    "ShippingAddress": {
      "Street": "123 Tech Lane",
      "City": "Innovation City",
      "State": "CA",
      "ZipCode": "94043",
      "Country": "USA"
    }
  }
}

```