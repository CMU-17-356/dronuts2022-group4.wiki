```
// Donut
{
  "id": 0,
  "name": "Chocolate Frosting Donut",
  "price": 3.0,
  "desc": "Regular donut with chocolate frosting",
  "img_url": "www.google.com",
  "nutrition_info": ["GF", "kosher"]
}

// Customer
{
  "id": 0,
  "first_name": "Dennis",
  "last_name": "Lo",
  "phone_number": "1234567890"
  "email": "testemail@gmail.com"
}

// Drone
{
  "id": 0,
  "long": 49,
  "lat": 83,
  "battery": 0.83
}

// Order
{
  "id": 0,
  "customer": new ObjectId("620c0f6b3209801bc1c0edee"),
  "address": "5000 Forbes Ave",
  "status": "completed"
  "purchase_date": new Date('2022-02-15')
  "items": [new ObjectId("620c0f6b3209801bc1c0ee17"),
            new ObjectId("620c0f6b3209801bc1c0ee18")]
}

```