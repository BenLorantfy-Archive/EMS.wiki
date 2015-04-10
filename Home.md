#DataBase Schema
name|type|length

##User Table
* id|INT|11
* username|VARCHAR|255
* password|VARCHAR|255
* securityLevel|INT|11

#SQL Syntax
To insert:

`INSERT INTO User (id, username, password, securityLevel) VALUES (3,'greg','password', 4);`

`INSERT INTO Company (id, corporationName, dateOfIncorporation) VALUES (2,'Bing','1992-03-3');`

`INSERT INTO Contractor (id, company_id, buisnessNumber, contractStartDate, contractStopDate, fixedContractAmount) VALUES (2,3,'2281488', '2013-01-01', '2014-03-02', 12345.67);`

* You **MUST** specify id. That is will be the id of user making change.
* If that user does not exist, null will be added in "user_id" field of audit record.
* Actual record id will be generated with auto increment. You don't have to worry about it.

***
To Update:

`UPDATE User SET id = 1, password = '123456', securityLevel = 2 WHERE (id = 5);`

`UPDATE Company SET id = 2, corporationName = 'Apple' WHERE (id = 1);`

* Again, you **MUST** specify id. That is will be the id of user making change.
* If that user does not exist, null will be added in "user_id" field of audit record.
* Actual record id will not be changed.