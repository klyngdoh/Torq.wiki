# Torq

## Team Members:

Kenneth Lyngdoh (CCIS: klyngdoh, NEU Email: lyngdoh.k@husky.neu.edu)  
Sanchit Saini (CCIS: sanchit007, NEU Email: saini.sa@husky.neu.edu)  
Suhas Mohan (CCIS: suhas2112, NEU Email: mohan.su@husky.neu.edu)  
Sushruth Bhandary (CCIS: bhandary11, NEU Email: bhandary.s@husky.neu.edu)  

## ABSTRACT:

Torq is a car rental marketplace. 

Torq is like the Airbnb of car rentals, where people can put their own cars up for rent. The site will have three important sets of users i.e. The person putting their car up for rent, the person renting it and the administrators. 

All three sets of users will have different privileges. When a user (rentee) wishes to put his car up for rent, he fills up a form which includes the details and pictures of the car. He then waits for approval to proceed to the next stage. On the other end, the administrator receives a request for the car and they can choose to accept the request or deny it. If the request is accepted, the rentee can go ahead and complete the application which includes information like the expected rent etc. When a user wishes to rent a car, he can see a list of all the cars, as well as sort and filter it, that are up for rent and can select the car of his choice. Upon selection, the owner of the car receives a notification and they can decide on whether to accept or decline the request to rent the car. The payment will be completed only after the owner accepts the request. 

## How to Torq
[![IMAGE ALT TEXT HERE](http://img.youtube.com/vi/9LbVFmTKalc/0.jpg)](https://www.youtube.com/watch?v=9LbVFmTKalc)

## Trello Project Management Link
[Trello](https://trello.com/b/VNqFDdQ3/torq)

## Technology Stack
### Frontend
* Bootstrap
* AngularJS
* CSS3

### Backend
* NodeJS
* ExpressJS
* PassportJS

### Data Layer
* MongoDB
* Mongoose


## Types of Users and Functionality
### Customer
* Login, Register
* Login with Facebook and Google
* Search for Cars in a specified city, pick-up date and return date
* Filter search results by
  * Car Type
  * Price Range
  * Transmission Type
  * Fuel Type
* Checkout and book the car
* View profile
* View upcoming and past rentals
* Leave reviews for the renters and the cars rented by them
* Edit profile

### Renter
* Login, Register
* Login with Facebook and Google
* List car for rent
* Approve/Reject rental requests
* Modify listing
* Remove listing
* View, Edit profile
* View upcoming and past rentals
* Leave reviews for customers who rented their car

### Administrator
* Login
* Approve/Reject car listing requests
* View customer support requests

