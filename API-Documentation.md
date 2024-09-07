# API Documentation

Below are the available API endpoints for the system:

### Reservation API:
- **GET** `/admin/reservation/api/reservations`  
  Retrieves all reservations.
  
- **POST** `/admin/reservation/confirm/{id}`  
  Confirms a reservation by ID.
  
- **POST** `/admin/reservation/cancel/{id}`  
  Cancels a reservation by ID.

### Product & Category API:
- **GET** `/api/products`  
  Retrieves all available products.

- **GET** `/api/categories`  
  Retrieves all product categories.
