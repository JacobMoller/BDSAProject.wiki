# Setup
1. Pull the Docker branch. 
2. Start your Docker App
3. Open a powershell terminal (inside vscode) and write the following command:
```powershell
docker-compose up
```
Be sure to be in the following root as the docker-compose.yml file.

4. Open up your Azure Data Studio
5. Add a new connection: 
> - Connection Type: Microsoft sql server
> - Server: localhost
> - Auth type: SQL login
> - User name: sa
> - Password: P@55w0rd
6. Open a new Query tool
Be sure that you have the right connection: "ProjectBank" (Find it in the toolbar where the "run" button is located)

7. Run the following Queries: 
```sql
SELECT *
  FROM [ProjectBank].[dbo].[User]

SELECT *
    FROM [ProjectBank].[dbo].[Project]
```

Two tables should be shown with some test data. 

8. Open up a new powershell terminal and write the following: 
```powershell
docker stop bdsaproject_mssql_1
```
9. Verify in your Docker app that the container has stopped.
10. Write the following in the same powershell terminal as mentioned above: 
```powershell
docker start bdsaproject_mssql_1
``` 
11. Go to your Azure Data Studio Refesh your connection and verify that the test data is still there

12. Thats it. 