#### Users
Schema
* First: String
* Last: String
* CellNumber: String
* Address: String
* City: String
* State: String
* ZipCode: String
* Email: String
* Password: String (hashed by user model object)
* EbayUsername: String
* EbayRating: Number
* Image: String (image stored in /public/images)
* IsExpert: Boolean
  * default: false
  * set to true if user is an expert

#### Items
Schema
* Owner: ObjectId (_id from User object)
* Title: String
* Description: String
* Address: String
* City: String
* State: String
* ZipCode: String
* Images: \[ String \] 
  * Array of strings. 
  * Images stored in /public/images
  * Display using http://site/images/"image_name"
* ListPrice: Number
* ListPercentage: Number
* Expert: ObjectId (Assigned when purchased by expert)
* ListDate: Date - default: Now
* AcceptedDate: Date