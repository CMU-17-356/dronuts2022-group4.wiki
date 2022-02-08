```
// Donut
{
  "id": Number,
  "price": Number,
  "name": String,
  "desc": String,
  "img_url": String,
  "nutrition_info": [String]
}

// Customer
{
  "id": Number,
  "first_name": String,
  "last_name": String,
  "phone_number": String
}

// Drone
{
  "id": Number,
  "long": Number,
  "lat": Number,
  "battery": Number
}

// Order
{
  "id": Number,
  "customer_id": Number,
  "address": String,
  "completed": Boolean
}

// Order Item
{
  "id": Number,
  "order_id": Number,
  "donut_id": Number
}
```