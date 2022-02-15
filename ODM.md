```
// Donut
{
  "id": Number,
  "name": String,
  "price": Number,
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
  "email": String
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
  "customer": Schema.Types.ObjectId,
  "address": String,
  "status": String,
  "purchase_date": Date,
  "items": [Schema.Types.ObjectId]
}

```