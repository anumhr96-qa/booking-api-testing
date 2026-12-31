# Booking API: test results and bug reports

**Run date:** 31 December 2026, 17:40 IST  
**Tool:** Postman web, Collection Runner, 1 iteration  
**Environment:** https://restful-booker.herokuapp.com (public practice API)  
**Result:** 17 requests, 24 checks: 18 passed, 6 failed, 0 errors

Base request for BUG-01 to BUG-04: `POST /booking` with `Content-Type: application/json`, using a valid booking with one change.

```json
{"firstname":"Asha","lastname":"Demo","totalprice":150,"depositpaid":true,
 "bookingdates":{"checkin":"2027-02-01","checkout":"2027-02-05"}}
```

The expected status codes are the tester's expectation of good API behaviour.

| ID | Test | Title | Change / steps | Expected | Actual | Severity | Priority |
|---|---|---|---|---|---|---|---|
| BUG-01 | API06 | Missing first name causes a server error | Remove `firstname` | 400 | 500 | Medium | Medium |
| BUG-02 | API07 | Negative price is accepted | `totalprice`: -500 | 400 | 200 | High | High |
| BUG-03 | API08 | Checkout before check-in is accepted | `checkin`: 2027-02-05, `checkout`: 2027-02-01 | 400 | 200 | High | High |
| BUG-04 | API09 | Text is accepted as a price | `totalprice`: "abc" | 400 | 200 | High | Medium |
| BUG-05 | API12 | Wrong password returns success status | `POST /auth` with a valid username and a wrong password | 401 | 200 (no token issued) | Low | Medium |

**Status of all reports:** Open

## Observation, not logged as a bug

**API16, delete booking:** returns 201 where the test expects 200 or 204. The API's own documentation says 201, so it behaves as documented. 200 or 204 would be the usual convention.
