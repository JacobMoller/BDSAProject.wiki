Welcome to the BDSAProject wiki for Mr. Stacks Fangruppe!

## Getting Started

## Commands - Cheat Sheet

1. Clone the repository using:
```
git clone https://github.com/JacobMoller/BDSAProject.git
```
2. Follow the [Setting up Docker](https://github.com/JacobMoller/BDSAProject/wiki/Setting-up-docker#setup) article
3. Go to the ProjectBank.Server folder and run the program with:
```
dotnet run
```
4. Open the localhost connection in a browser
### General
To run the program go to ProjectBank/Server and run:
```
dotnet run
```
### Docker
#### Setup Docker
See the [Setting up Docker](https://github.com/JacobMoller/BDSAProject/wiki/Setting-up-docker#setup) article.
#### Update to a new migration
From the ProjectBank/Infrastructure folder:
```
dotnet ef database update -s ../Server 
```
### Testing
#### Generate Test Report (Coverlet coverage report)
See the [Generate Test Report](https://github.com/JacobMoller/BDSAProject/wiki/Generating-test-reports) article.

## License
GPL FLOSS license.
