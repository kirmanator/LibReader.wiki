# Lib Reader Wiki :books:

## Dependencies

1. .NET 8
<br>&nbsp;&nbsp;&nbsp;&nbsp; 📘 https://dotnet.microsoft.com/en-us/download/dotnet/8.0
<br>&nbsp;&nbsp;&nbsp;&nbsp; 📘 Ensure that you download the latest version of `ASP.NET Core Runtime` (8.0.10 in this case)
2. Angular 18
<br>&nbsp;&nbsp;&nbsp;&nbsp; 📕 https://angular.dev/tools/cli/setup-local
3. SQL Server 16
<br>&nbsp;&nbsp;&nbsp;&nbsp; a. https://www.microsoft.com/en-us/sql-server/sql-server-downloads
<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 📙 Download the version found under `Express`
<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 📙 When generating a new server instance, name it `SQLEXPRESS2022`
<br>&nbsp;&nbsp;&nbsp;&nbsp; b. Install a SQL client of your choosing to interact with the SQL server database
<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 📙 In the `sql` folder is a file called `setyp.sql`. Once your connection to your server instance has been established, run this script to create and populate your tables with sample data. In the same folder lies a second script `teardown.sql` to drop all tables, for anyone who would like to make edits or expansions to the existing schema.
## Setup

Once all dependencies have been installed and your database has been set up, ensure that you're able to access both the `ng` and `dotnet` cli:
- navigate to `LibraryAPI/LibraryApp` and run `ng --version`
- navigate to `LibraryAPI/LIbraryAPI` and run `dotnet help`

An error with either of these commands in their respective locations may indicate that they haven't been properly installed.

## Running LibReader

1. Open 2 powershell windows
2. In the first, navigate to the angular app (`_Your_Repo_Location_/LibraryAPI/LibraryApp`) and run `ng serve`
- Be sure that you have no other processes running on port `4200`
3. In the second, navigate to the dotnet web app (`_Your_Repo_Location_/LibraryAPI/LibraryAPI`) and run `dotnet run`

Open a chrome browser window and enter the url `localhost:4200`. The app should be up and running at this point.

### Notes

Default account credentials for a non-librarian user is `user` and `password`.
<br>
Default account credentials for a librarian user is `lib` and `password`.