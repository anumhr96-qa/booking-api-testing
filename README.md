# Demo Project: Booking API Testing

API tests in Postman for [Restful-Booker](https://restful-booker.herokuapp.com), a public practice API.

Status: last run on 31 December 2026: 18 checks passed, 6 failed, 0 errors. See [the bug reports](BUG-REPORTS.md) for the 5 bugs found.

## What is covered

Health check, create, read, filter, full and partial update, and delete.

Negative cases: missing field, negative price, wrong date order, wrong data type, unknown id.

Security: update and delete without login, wrong password.

Response schema check.

## How to run

Import `booking-api.postman_collection.json` into Postman. In the collection's Variables tab, set the current value of `username` and `password` to the demo values in the Restful-Booker documentation. Run the whole collection, in order.

Some tests are written to the expected behaviour, so they fail where the API behaves differently.
