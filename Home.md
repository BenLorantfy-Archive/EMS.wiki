#DataBase Schema
name|type|length

##User Table
* id|INT|11
* username|VARCHAR|255
* password|VARCHAR|255
* securityLevel|INT|11

#SQL Syntax
To insert:

`INSERT INTO User (id, username, password, securityLevel)
VALUES (1, "general", "$2y$10$DU3uoyhM9VsekGRL9HB0zOwVNQbMHrjD9IL0n/BzwTElQBROY7NBi", 0);`

`INSERT INTO Company(id, companyName)
VALUES (1, "Omnicorp");`

`INSERT INTO Person (id, firstName, lastName, SIN, dateOfBirth)
VALUES (1, "Cool" , "Guy" , "1337" , "1999/9/9");`

`INSERT INTO Contractor(id, company_id, corporationName, dateOfIncorporation, buisnessNumber, contractStartDate, contractStopDate, fixedContractAmount)
VALUES (1, 1, "Tech Solutions", "1984/5/6", "11010101", "1999/1/1", "2009/1/1", 100000);`

`INSERT INTO Employee (id, company_id, person_id, workStatus, reasonForLeaving)
VALUES (1, 1, 1, "inactive", "");`

`INSERT INTO FullTimeEmployee(id, employee_id, dateOfHire, dateOfTermination, salary)
VALUES (1, 1, "2007/2/2", "2009/3/3", 9999);`

`INSERT INTO PartTimeEmployee(id, employee_id, dateOfHire, dateOfTermination, hourlyRate)
VALUES (1, 1, "2007/2/2", "2009/3/3", 42);`

`INSERT INTO SeasonalEmployee(id, employee_id, season, piecePay, seasonYear)
VALUES (1, 1, "spring", 26, 2010);`

`INSERT INTO Timecard(id, employee_id, info_title, date, monday, tuesday, wednesday, thursday, friday, saturday, sunday)
VALUES (1, 1, "hours", (SELECT NOW()), 8, 8, 8, 8, 8, 0, 0);`

* You **MUST** specify id. That is will be the id of user making change.
* If that user does not exist, null will be added in "user_id" field of audit record.
* Actual record id will be generated with auto increment. You don't have to worry about it.

***
To Update:

`UPDATE User SET id = 2, username = "looser", password = '123456', securityLevel = 2 WHERE (id = 3);`

`UPDATE Company SET id = 2, companyName = "Greg Solutions" WHERE (id = 1);`

`UPDATE Person SET id = 2, firstName = "Ben", lastName = "Lorantfy", SIN = "91457693", dateOfBirth = "1991/1/1" WHERE (id = 1);`

`UPDATE Contractor SET id = 2, corporationName = "No Solutions", dateOfIncorporation = "1991/1/1", buisnessNumber = "11111111",
contractStartDate = "1991/1/1", contractStopDate = "1991/1/1", fixedContractAmount = 228 WHERE (id = 1);`

`UPDATE Employee SET id = 2, workStatus = "active", reasonForLeaving = "no reasons" WHERE (id = 1);`

`UPDATE FullTimeEmployee SET id = 2, dateOfHire = "1991/1/1", dateOfTermination = "1991/1/1", salary = 1337 WHERE (id = 1);`

`UPDATE PartTimeEmployee SET id = 2, dateOfHire = "1991/1/1", dateOfTermination = "1991/1/1", hourlyRate = 11 WHERE (id = 1);`

`UPDATE SeasonalEmployee SET id = 2, season = "winter", piecePay = 22, seasonYear = 1991 WHERE (id = 1);
UPDATE Timecard SET id = 2, info_title = "pieces", date = "1991/1/1", monday = 6, tuesday = 6, wednesday = 6,
thursday = 6, friday = 6, saturday = 6, sunday = 6 WHERE (id = 1);`

* Again, you **MUST** specify id. That is will be the id of user making change.
* If that user does not exist, null will be added in "user_id" field of audit record.
* Actual record id will not be changed.