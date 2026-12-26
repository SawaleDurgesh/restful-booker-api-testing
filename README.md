# Restful Booker API Testing – Postman

API testing of [Restful Booker](https://restful-booker.herokuapp.com), plus a comparison of browser requests and Postman on automationintesting.online.

## What is covered
- Token-based authentication
- Create, read, update, partial update and delete booking
- Chained requests using `token` and `bookingId` variables
- JavaScript assertions for status code, response data, response time and Content-Type
- Negative and exploratory testing
- Application vs Postman comparison using Chrome DevTools

## Observations
| Scenario | Behaviour |
|----------|-----------|
| Invalid booking ID | 404 Not Found |
| Invalid data types | 500 error |
| Missing fields | 500 error (in tested cases) |
| Invalid or impossible dates | Accepted or changed |
| Negative or zero price | Accepted |
| Decimal price | Returned as integer |

Some of these may be defects, depending on the business requirements.

## How to run
1. Import the collection JSON into Postman.
2. Set the collection variable `baseUrl` to `https://restful-booker.herokuapp.com`.
3. Run the folders in this order: Authentication, Booking Creation, Get Booking, Update Booking, Delete Booking.

## Files
- `Restful_Booker_API_Testing_postman_collection1.json`
- `API_Testing_Project_Report__1_.docx`

## Author
Durgesh Sawale
