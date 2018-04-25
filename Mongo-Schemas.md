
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
  comments:[commentSchema],
  photos:[String]  
} 
```

## Car Schema
```javascript
{
  _id: Number,
  make: String,
  model: String,
  type: {
    type: String,
    enum: ["Compact", "Sedan", "SUV", "Sports", "Luxury"]
  },
  transmission: {
    type: String,
    enum: ["Automatic", "Manual"]
  },
  fuel: {
    type: String,
    enum: ["Petrol", "Diesel"]
  },
  pricePerDay: Number,
  description: String,
  year: Number,
  mileage: Number,
  vin: String,
  photos: [String],
  trips: [tripSchema],
  renter: {_id: String, firstName: String, lastName: String, displayPicUrl: String},
  rating: Number,
  comments: [commentSchema],
  location: {
    type: {type: String, default: 'Point'},
    coordinates: {type: [Number]}
  },
  approved: String
}
```

## Trips Schema
```javascript
{
  customer: {_id: String, firstName: String, lastName: String, displayPicUrl:String},
  renter: {_id: String, firstName: String, lastName: String, displayPicUrl:String},
  startDate: Date,
  endDate: Date,
  location: {
    type: {type: String, default: 'Point'},
    coordinates: {type: [Number]}
  },
  status: {
    type: String,
    enum: ["New", "Approved", "Ongoing", "Completed"]
  }
}
```

## Comments Schema
```javascript
{
  date: Date,
  rating: Number,
  commentorId: String,
  comment: String,
  commentorName: String,
  commentorPhoto: String
}
```
## Support Schema
```javascript
{
  _id: Number,
  name: String,
  email: String,
  subject: String,
  message: String,
  viewed: Boolean
}