# REST APIs

| Method  | Path | Operation |
| ------------- | ------------- | ------------- |
| POST | /api/user/login | Renter/Customer/Admin Login |
| POST | /api/user/fbLogin | Facebook/Google Login |
| POST | /api/user/:type/ register | Renter/Customer Register |
| GET | /api/user/loggedIn | Renter/Customer/Admin Authenticated Status |
| GET | /api/user/logout | Renter/Customer/Admin Logout |
| GET | /api/user/count | Get User Count |
| POST | /api/user/:userId/comment | Add comment for userId |
| GET | /api/user/:userId | Get user info by ID |
| POST | /api/car/addCar | Add new car |
| POST | /api/car/searchCar | Search and filter cars |
| GET | /api/car/:carId | Find Car by ID |
| POST | /api/car/approveCar | Approve Car |
| POST | /api/car/declineCar | Decline Car |
| GET | /api/car/unapprovedCars | Get list of unapproved cars |
| GET | /api/car/count | Get count of cars |
| POST | /api/car/:cid/book | Book car with carId |
| POST | /api/car/:cid/comment | Add comment for carId |
| GET | /api/trip/trips | Get all trips for loggedIn user |
| GET | /api/trip/pendingApprovals | Get all trips pending approval for loggedIn user |
| POST | /api/trip/:tid/changeStatus | Change status of trip to Approved/Declined |
| POST | /api/support/messages | Add support message |
| GET | /api/support/unread | Get unread support messages |
| GET | /api/support/read | Get read support messages |
| POST | /api/support/view | View support message |
| GET | /api/support/count | Get count of support messages |
