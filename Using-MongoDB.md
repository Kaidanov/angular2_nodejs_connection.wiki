goto folder of mongodb 
run mongod.exe to run the server of mongodb
run mongo.exe  run the client.. we won't need it because we"ll use node.js

inside mongo.exe we can check data in the db

	Ø use node-angular  //swithes to dn node-angular
	Ø show collections //instead of tables
	Ø db.messages.find() //gets the data of the tables/collections
	Ø db.users.find({firstName: "tzvi1"})

In your editor terminal or command line
Mongoose - a helper to access the MongoDB
	Ø npm install --save mongoose
	Ø npm install mongoose-unique-validator

___

If you want to learn more about MongoDB and Mongoose, the following Links should be helpful:

Official MongoDB Page: https://www.mongodb.com/

Setup Instructions on Official Page (choose your OS): https://docs.mongodb.com/manual/administration/install-community/

Mongoose Docs: http://mongoosejs.com/docs/guide.html
