# Table of Contents

- [macOS](#macOS)
- [Linux](#linux)
- [Windows](#windows)

# macOS

### Prerequisites

- [.NET Core 3.1 SDK](https://docs.microsoft.com/en-gb/dotnet/core/install/sdk?pivots=os-macos),
- Docker (`brew cask install docker`),
- [Node.js (and npm)][6],
- Angular CLI (`npm install -g @angular/cli`).

### Installation

1. Setup SQL Server Docker container by following [Microsoft's tutorial][2] or by doing the following:

```bash
docker run -e "ACCEPT_EULA=Y" \
   -e "SA_PASSWORD=<your_password>" \
   -p 1433:1433 \
   --name sql1 \
   -d mcr.microsoft.com/mssql/server
```

Create the database.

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

2. Change the `Program.cs` file in the `Smp.Migrations` project.

```csharp
var connectionString = new SqlConnectionStringBuilder
{
    DataSource = ".",
    InitialCatalog = "SMP",
    UserID = "sa", // "sa" is the default username for SQL Server
    Password = "<your_password>"
}.ConnectionString;
```

3. Run the migrations.

```bash
cd smp/src/Smp.Migrations
dotnet build
dotnet run
```

4. Build the client app.

```bash
cd smp/src/Smp.Web/ClientApp
npm install
ng build
```

5. Build and run the API.

```bash
cd smp/src/Smp.Web
dotnet build
dotnet run
```

The app should now running at https://localhost:5001/.

# Linux

### Prerequisites

- [.NET Core 3.1 SDK][3],
- Docker ([Ubuntu][4], [Debian][7] [Debian guide can work for Ubuntu with `apt install`]),
- [Node.js (and npm)][6],
- Angular CLI (`npm install -g @angular/cli`).

### Installation

1. Create a Docker container from the Microsoft SQL Server image ([guide][2]).

2. Setup SQL Server Docker container by following [Microsoft's tutorial][2] or by doing the following. You may need to adjust the image for your Linux distribution.

```bash
docker run -e "ACCEPT_EULA=Y" \
   -e "SA_PASSWORD=<your_password>" \
   -p 1433:1433 \
   --name sql1 \
   -d mcr.microsoft.com/mssql/server
```

Create the database.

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

3. Create `appsettings.json` in `smp/src/Smp.Web` and add the required values ([example][5]). You will need to create your own signing key, and you will need to change the DB connection string to be valid for you.

4. Edit `smp/src/Smp.Migrations/Program.cs` to fit your DB connection string.

5. Run the `Smp.Migrations` with `dotnet run` to set up the local SQL database.

6. Build the client app.

```bash
cd smp/src/Smp.Web/ClientApp
npm install
ng build
```

7. Build and run the API.

```bash
cd smp/src/Smp.Web
dotnet build
dotnet run
```

The app should now running at https://localhost:5001/.

# Windows

### Prerequisites

- [.NET Core 3.1 SDK][8]
- [SQL Server][11] (if not running SQL Server in a Docker container)
- Docker (optional: only if intending on running SQL Server in a Docker container.)
- [Node.js (and npm)][download][10]
- Angular CLI (`npm install -g @angular/cli`)

Note: If you are intending on running SQL Server in a Docker container, Hyper-V is required to run Docker Desktop in Windows, otherwise you will need to create a VM using software such as VirtualBox and VMware.

### Installation

1. If running SQL Server in a Docker container (see the guide in the Linux section), ensure the SQL Server Docker container is running. Otherwise, ensure SQL Server is running.

2. Create a database named SMP.

3. Create `appsettings.json` in `smp/src/Smp.Web` and add the required values ([example][5]). You will need to create your own signing key, and you will may to change the DB connection string to be valid for you (SQL Server should be fine, but SQL Express will require changes to the connection string).

4. Edit `smp/src/Smp.Migrations/Program.cs` to fit your DB connection string if necessary.

5. Run the `Smp.Migrations` with `dotnet run` to set up the local SQL database.

6. Build the client app.

```bash
cd smp/src/Smp.Web/ClientApp
npm install
ng build
```

7. Build and run the API.

```bash
cd smp/src/Smp.Web
dotnet build
dotnet run
```

The app should now running at https://localhost:5001/.

<!-- REFERENCES -->

[1]: https://docs.microsoft.com/en-gb/dotnet/core/install/sdk?pivots=os-macos
[2]: https://docs.microsoft.com/en-us/sql/linux/quickstart-install-connect-docker?view=sql-server-ver15&pivots=cs1-bash
[3]: https://docs.microsoft.com/dotnet/core/install/linux-package-managers
[4]: https://docs.docker.com/install/linux/docker-ce/ubuntu/
[5]: https://github.com/smp-org/smp#dependencies
[6]: https://nodejs.org/en/download/package-manager/
[7]: https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-debian-10
[8]: https://dotnet.microsoft.com/download/dotnet-core/3.1
[10]: https://nodejs.org/en/download/
[11]: https://www.microsoft.com/en-in/sql-server/sql-server-downloads
