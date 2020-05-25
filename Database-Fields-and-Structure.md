This application will use AWS Dynamo DB as its database. 

Table Campers

Personal Atributes:
* Camper ID -  int (Partition Key)
* Camper First Name - str
* Camper Last Name - str (Secondary partition key)
* DOB - str - datetime format (python) (Secondary Sort Key)
* Commuter - str
* Grade - int
* Primary Position - str
* Secondary Position - str
* Shirt Size - str
Same table every camper, you can have all information for one camper in that "Document" 
Skills/Camp Specific Attributes
* Forearm Pass - int
* Overhead Pass - int
* Attack - int
* Serve - int
* Quads - int
* total - int - can i have a field thats the sum of other fields? or do i calculate in the lambda prob just trigger something to update the value whenever an attribute is updated
* group - int
Optional 
* Standing Reach - int
* Attack Reach - int
* Vertical Jump - int
* camper image - str - Store images in s3 then put a url to the s3 image in the db, that way i dont render the images on the fly from the db.

