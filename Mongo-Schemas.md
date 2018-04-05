# Mongo Schemas

## User schema
```javascript
{ 
  _id: Number,  
  username: String,  
  password: String,  
  firstName: String,  
  lastName: String,  
  email: String,  
  dob: Date,  
  dateCreated: Date,  
  displayPicUrl: String,  
  licenseUrl: String,  
  type: String,  
  rating: Number,  
  comments:[commentSchema]  
} 
```

## Car Schema
```javascript
{
  _id: Number,
  make: String,
  model: String,
  year: Number,
  mileage: Number,
  VIN: String,
  photos:[String],
  trips: [tripSchema],
  renterId: Number,
  rating: Number,
  comments: [commentSchema]
}
```

## Trips Schema
```javascript
{
  customer: {_id: String, firstName: String, lastName: String, displayPicUrl:String},
  renter: {_id: String, firstName: String, lastName: String, displayPicUrl:String},
  startDate: Date,
  endDate: Date,
  carId: Number 
}
```

## Comments Schema
```javascript
{
  user: {_id: String, firstName: String, lastName: String, displayPicUrl:String},
  date: Date,
  comment: String
}
```