### Installing global tools needed (just once)
1. Run the follow commands in the terminal
```powershell
dotnet tool install --global coverlet.console 
```
```powershell
dotnet tool install -g dotnet-reportgenerator-globaltool
```
### Generating test reports
1. Go to the Infrastructure.Tests folder
2. Running the follow command will generate a coverage.cobertura.xml file in the Infrastructure.Tests/Reports folder.
```powershell
dotnet test /p:CollectCoverage=true /p:CoverletOutputFormat=cobertura /p:Exclude="[xunit.*]*" -p:CoverletOutput='./Reports/'
```
3. In a powershell terminal run the following command from the Infrastructure.Tests folder.
```powershell
reportgenerator "-reports:Reports/coverage.cobertura.xml" "-targetdir:./Reports"
```
4. The command has generated a bunch of files in the Infrastructure.Tests/Reports folder.
5. Open the index.html to view the report

