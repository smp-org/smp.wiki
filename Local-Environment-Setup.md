## macOS

### Prerequisites
- `dotnet` runtime,
- Docker with MS SQL Server.

#### Installation

1. Download and install the .NET Core SDK from [the Microsoft's website][1].
2. Install Docker
```bash
brew cask install docker dotnet
```
3. Setup Docker by following [the Microsoft's tutorial][2].

## Linux

### Prerequisites
- .NET Core 3.1 SDK ([installation guide][3])
- Docker (installation guides: [Ubuntu][4], [Debian][7] [Debian guide can work for Ubuntu with `apt install`])
- git (`sudo apt install git`)
- Node.js (and npm) ([installation guide][6])
- Angular CLI (`npm install -g @angular/cli`)

### Installation
1. Create a Docker container from the Microsoft SQL Server image ([guide][2] note: you may need to adjust the image for your Linux distribution).
2. Create a database named SMP.
3. Clone the SMP repository (`git clone https://github.com/smp-org/smp.git`).
4. cd to smp/src/
5. Create `appsettings.json` in src/Smp.Web/ and add the required values ([example][5] note: you will need to create your own signing key, and you will need to change the connection string to be valid for you).
6. Execute `dotnet build` to build the projects.
7. Execute `dotnet test` to run the tests.
8. cd to src/Smp.Web/ClientApp.
9. Execute `npm install` to get all the npm packages needed for the SMP Web App.
10. Execute `ng build` to build the Web App.
11. Execute `cd ..` to return to the Smp.Web directory.
12. Execute `dotnet run` to launch the Web App.
13. Navigate to `https://localhost:5001` to access the SMP Web App.

<!-- REFERENCES -->
[1]: https://dotnet.microsoft.com/download
[2]: https://docs.microsoft.com/en-us/sql/linux/quickstart-install-connect-docker?view=sql-server-ver15&pivots=cs1-bash
[3]: https://docs.microsoft.com/dotnet/core/install/linux-package-managers
[4]: https://docs.docker.com/install/linux/docker-ce/ubuntu/
[5]: https://github.com/smp-org/smp#dependencies
[6]: https://nodejs.org/en/download/package-manager/
[7]: https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-debian-10