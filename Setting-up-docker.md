# Setup
1. Pull the ProjectBankContext branch. 
2. Start your Docker App
3. Inside VSCode navigate to ProjectBank.Server and write this: 
```powershell
$connectionString = "Server=localhost;Database=ProjectBank;User Id=sa;Password=P@55w0rd"
```

```powershell
dotnet user-secrets set "ConnectionStrings:ProjectBank" "$connectionString"
```

```powershell
docker compose up
```

4. Open up your Azure Data Studio


5. Add a new connection: 
> - Connection Type: Microsoft sql server
> - Server: localhost
> - Auth type: SQL login
> - User name: sa
> - Password: P@55w0rd

6. Verify that you can open the connection. 

7. In VSCode Open a new powershell, navigate to ProjectBank.Infrastructure and write:
```powershell
dotnet ef database update -s ../ProjectBank.Server 
```

8. In VSCode Open a new powershell, navigate to ProjectBank.Server and write:
```powershell
dotnet run
```

9. Go to Azure Data Studio, refesh the database and verify that test data exists. 

Our Entities are not correct so the tables have not migrated correctly. 