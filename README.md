# FriendSQLiteMVCVSCode

ASP.NET Core MVC app for managing friend/contact records, using SQLite via EF Core.

## Setup (after cloning)

1. **Restore NuGet packages**
   ```
   dotnet restore
   ```

2. **Restore front-end libraries** (Bootstrap, jQuery, jQuery Validation — not committed to the repo)
   ```
   dotnet tool install -g Microsoft.Web.LibraryManager.Cli
   libman restore
   ```

3. **Create the local database**
   The SQLite database file is not committed. Run EF Core migrations to create it:
   ```
   dotnet ef database update
   ```
   (If `dotnet-ef` isn't installed: `dotnet tool install -g dotnet-ef`)

4. **Run the app**
   ```
   dotnet run
   ```

## Notes for contributors

- `wwwroot/lib/` (Bootstrap, jQuery, etc.) is gitignored — restored via `libman restore`, not committed.
- `Data/*.db` is gitignored — each developer generates their own local database via migrations.
- `wwwroot/images/` is gitignored — add your own sample images locally if needed for testing uploads.
- Check `appsettings.Development.json` before committing — don't commit real connection strings or secrets.
