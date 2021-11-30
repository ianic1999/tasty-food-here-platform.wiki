# REST API Documentation

## Endpoints overview tables

### AuthenticationController - **/api/auth**
| Endpoint | Method | Security | Parameters | Response Status | Response Body |
|---|---|---|---|---|---|
| /register | POST | Public | Body: {id, firstName, lastName, phone, email, password, role} | 200 || 
| /login | POST | Public | Body: {phone, password, remember} | 200 | JWT Token | 

### BookingController - **/api/bookings**
| Endpoint | Method | Security | Parameters | Response Status | Response Body |
|---|---|---|---|---|---|
| / | GET| Private | Param: page, perPage | 200 | Page with bookings | 
| /{id}| GET | Private | Path: id | 200 | Booking |
| / | POST | Public | Body: {time, duration, tableId} | 201 | Booking | 
| /{id} | PUT | Private | Path: id, <br> Body: {id, time, duration, tableId} | 200 | Booking | 
| /{id} | DELETE | Private | Path: id | 204 || 

### FeedbackController - **/api/feedbacks**
| Endpoint | Method | Security | Parameters | Response Status | Response Body |
|---|---|---|---|---|---|
| / | GET| Public | Param: page, perPage | 200 | Page with feedaback | 
| /{id}| GET | Public | Path: id | 200 | Feedback|
| / | POST | Public | Body: {text, rating} | 201 | Feedback| 
| /{id} | DELETE | Private | Path: id | 204 || 

### MenuItemController - **/api/menu_items**
| Endpoint | Method | Security | Parameters | Response Status | Response Body |
|---|---|---|---|---|---|
| / | GET| Public | Param: page, perPage | 200 | Page with menu items | 
| /{id}| GET | Public | Path: id | 200 | Menu Item |
| / | POST | Private | FormData: name, price, category, image | 201 | Menu Item | 
| /{id} | PATCH | Private | Path: id, <br> FormData: name, price, category, image | 200 | Menu Item | 
| /{id} | DELETE | Private | Path: id | 204 || 

### OrderController - **/api/orders**
| Endpoint | Method | Security | Parameters | Response Status | Response Body |
|---|---|---|---|---|---|
| / | GET| Private | Param: page, perPage | 200 | Page with orders | 
| /{id}| GET | Private | Path: id | 200 | Order |
| / | POST | Public | Body: {bookingId, menuItemIds} | 201 | Order |
| /{id} | DELETE | Private | Path: id | 204 || 

### TableController - **/api/tables**
| Endpoint | Method | Security | Parameters | Response Status | Response Body |
|---|---|---|---|---|---|
| / | GET| Public | Param: page, perPage | 200 | Page with tables | 
| /{id}| GET | Public | Path: id | 200 | Table |
| / | POST | Private| Body: {ordinalNumber, nrOfSpots} | 201 | Table | 
| /{id} | PUT | Private | Path: id, <br> Body: {id, ordinalNumber, nrOfSpots} | 200 | Table | 
| /{id} | DELETE | Private | Path: id | 204 || 

### User Controller - **/api/users**
| Endpoint | Method | Security | Parameters | Response Status | Response Body |
|---|---|---|---|---|---|
| / | GET| Private | Param: page, perPage | 200 | Page with users | 
| /{id} | GET | private | Path: id | 200 | User |
| /me | GET | private || 200 | User |
| /{id} | PUT | Private | Path: id, <br> Body: {id, firstName, lastName, phone, email, password, role} | 200 | User | 
| /{id}/activate | POST | Private | Path: id | 200 || 
| /{id} | DELETE | Private | Path: id | 204 || 