# Table of Contents

- [macOS](#macOS)
- [Linux](#linux)
- [Windows](#windows)

# macOS

### Prerequisites
- `dotnet` SDK,
- Docker with MS SQL Server.

### Installation

1. Download and install the .NET Core SDK from [the Microsoft's website][1].
2. Install Docker
```bash
brew cask install docker dotnet
```
3. Setup Docker by following [the Microsoft's tutorial][2].
```bash
docker run -e "ACCEPT_EULA=Y" \
   -e "SA_PASSWORD=<your_password>" \
   -p 1433:1433 \
   --name sql1 \
   -d mcr.microsoft.com/mssql/server
```
4. Create the database.

```bash
# Connect to the Docker container
sudo docker exec -it sql1 "bash"
```

```bash
# Connect to the SQL Server
/opt/mssql-tools/bin/sqlcmd -S localhost -U SA -P "<your_password>"
```

```SQL
-- Create the database
CREATE DATABASE SMP
GO
```

5. Change the `Program.cs` file in the `Smp.Migrations` project.

```csharp
var connectionString = new SqlConnectionStringBuilder
{
    DataSource = ".",
    InitialCatalog = "SMP",
    UserID = "sa", // "sa" is the default username for SQL Server
    Password = "<your_password>"
}.ConnectionString;
```

6. Run the migrations.

```bash
cd smp/src/Smp.Migrations
dotnet build
dotnet run
```

7. Build the client app.

```bash
cd smp/src/Smp.Web/ClientApp
npm install
ng build
```

8. Build and run the API.

```bash
cd smp/src/Smp.Web
dotnet build
dotnet run
```

The app is now running at https://localhost:5001/.

# Linux

### Prerequisites
- .NET Core 3.1 SDK ([installation guide][3])
- Docker (installation guides: [Ubuntu][4], [Debian][7] [Debian guide can work for Ubuntu with `apt install`])
- git (`sudo apt install git`)
- Node.js (and npm) ([installation guide][6])
- Angular CLI (`npm install -g @angular/cli`)

### Installation
1. Create a Docker container from the Microsoft SQL Server image ([guide][2]). You may need to adjust the image for your Linux distribution.
2. Create a database named SMP.
3. Clone the SMP repository (`git clone https://github.com/smp-org/smp.git`).
4. cd into the repository directory.
5. Create `appsettings.json` in src/Smp.Web/ and add the required values ([example][5]). You will need to create your own signing key, and you will need to change the DB connection string to be valid for you.
6. Edit `src/Smp.Migrations/Program.cs` to fit your DB connection string.
7. Run the Smp.Migrations with `dotnet run` to set up the local SQL database.

Note: It may be required to run `npm install` and `ng build` in the ClientApp directory to run the Web App.

# Windows

### Prerequisites
- .NET Core 3.1 SDK ([download][8])
- SQL Server ([download][11]) (if not running SQL Server in a Docker container) 
- Docker (optional: only if intending on running SQL Server in a Docker container.)
- git ([download][9])
- Node.js (and npm) ([download][10])
- Angular CLI (`npm install -g @angular/cli`)

Note: If you are intending on running SQL Server in a Docker container, Hyper-V is required to run Docker Desktop in Windows, otherwise you will need to create a VM using software such as VirtualBox and VMware.

### Installation
1. If running SQL Server in a Docker container (see the guide in the Linux section), ensure the SQL Server Docker container is running. Otherwise, ensure SQL Server is running.
2. Create a database named SMP.
3. Clone the SMP repository (`git clone https://github.com/smp-org/smp.git`).
4. cd into the repository directory.
5. Create `appsettings.json` in src/Smp.Web/ and add the required values ([example][5]). You will need to create your own signing key, and you will may to change the DB connection string to be valid for you (SQL Server should be fine, but SQL Express will require changes to the conneciton string).
6. Edit `src/Smp.Migrations/Program.cs` to fit your DB connection string if necessary.
7. Run the Smp.Migrations with `dotnet run` to set up the local SQL database.

Note: It may be required to run `npm install` and `ng build` in the ClientApp directory to run the Web App.

<!-- REFERENCES -->
[1]: https://dotnet.microsoft.com/download
[2]: https://docs.microsoft.com/en-us/sql/linux/quickstart-install-connect-docker?view=sql-server-ver15&pivots=cs1-bash
[3]: https://docs.microsoft.com/dotnet/core/install/linux-package-managers
[4]: https://docs.docker.com/install/linux/docker-ce/ubuntu/
[5]: https://github.com/smp-org/smp#dependencies
[6]: https://nodejs.org/en/download/package-manager/
[7]: https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-debian-10
[8]: https://dotnet.microsoft.com/download/dotnet-core/3.1
[9]: https://git-scm.com/download/win
[10]: https://nodejs.org/en/download/
[11]: https://www.microsoft.com/en-in/sql-server/sql-server-downloads