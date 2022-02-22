When a baby is registered giving the details like weight, height at birth and  gender, they are stored in a database.
When two or more babies are registered from the same user, they get stored in the same local database as the previous.

| ID | Baby's_Name | Gender | Birthdate | Weight(at birth) | Height(at birth) |
|----| ------------|--------|-----------|------------------|------------------|
  
Two tables are created to hold the information like weight which varies according to the age, height which varies according to the age and the id of the baby.

| ID | Age | Weight |
|----|-----|--------|


| ID | Age | Height |
|----|-----|--------|

Another table is created with the date of vaccination, the vaccine, whether they are given or not and ID. This table is populated with data comparing with the standard vaccination schedule and the dates calculated according to the birthdate.

| ID | Vaccine | Date of Vaccination | Received |
|----|---------|---------------------|----------|


There will be five fixed tables in the database including
1. Standard weights, age according to gender
2. Standard heights, age according to gender
3. Standard vaccination schedule

Male_Standard_Weight
| Age | Max_Standard weight for that age | Min_Standard weight for that age |
|-----|----------------------------------|----------------------------------|

Male_Standard_Height
| Age | Max_Standard height for that age | Min_Standard height for that age |
|-----|----------------------------------|----------------------------------|

Female_Standard_Weight
| Age | Max_Standard weight for that age | Min_Standard weight for that age |
|-----|----------------------------------|----------------------------------|

Female_Standard_Height
| Age | Max_Standard height for that age | Min_Standard height for that age |
|-----|----------------------------------|----------------------------------|

Vaccinations  
| Age | Vaccines |                  	                                	
|-----|----------|


 

