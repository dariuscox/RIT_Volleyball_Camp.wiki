This application will use AWS Dynamo DB as its database. 

Table Campers

Personal Atributes:
* Camper Name - PK?? or should i use id
* DOB
* Commuter
* Grade
* Primary Position
* Secondary Position
* Shirt Size

Same table every camper, you can have all information for one camper in that "Document" 
Skills/Camp Specific Attributes
* Forearm Pass
* Overhead Pass
* Attack
* Serve
* Quads
* total - can i have a field thats the sum of other fields? or do i calculate in the lambda prob just trigger something to update the value whenever an attribute is updated
* group 
Optional 
* Standing Reach
* Attack Reach
* Vertical Jump