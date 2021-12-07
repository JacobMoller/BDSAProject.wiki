1. We need to throw out our database - easy: 
```
docker compose down
```
2. We need to set up a clean docker: 
```
docker compose up
```
3. We now need to remake the database

- If you have changed in Project, User or Tags you need to follow the [[Migration Guide|Migration Guide]] throughout. 

- If you have not changed in any of the mentioned classes just do step 2 in [[Migration Guide|Migration Guide]]. 

4. Now everything is up and running. 
```
dotnet run
```