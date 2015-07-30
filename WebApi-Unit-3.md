1. What class handles seeding the database?
Configuration class.

2. What method do you use to add initial data?
Seed Method

3.  How do you make sure you don't add the data twice?
By using x => x.Id, we make sure that the same ID is not repeated twice.