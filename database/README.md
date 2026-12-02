# Database

HackEd uses SQL Server LocalDB. The database file ships with the project in:

`src/HackEdCTF.Web/HackEdCTF.Web/HackEdCTF.Web/App_Data/HackEdDB.mdf`

The connection string in `Web.config` uses `AttachDbFilename=|DataDirectory|\HackEdDB.mdf`, so it works wherever you clone the repository.

## If the database will not open

The error "Cannot open database ... requested by the login" usually means LocalDB still remembers the database from a different folder, or Visual Studio or IIS Express is holding the file. The steps below fix it without deleting any data.

1. Close the website and stop IIS Express.
2. In PowerShell, stop LocalDB:

   ```powershell
   sqllocaldb stop MSSQLLocalDB
   ```

3. Reopen Visual Studio and open SQL Server Object Explorer.
4. Expand `(localdb)\MSSQLLocalDB`. If a `HackEdDB` entry points to another folder, detach it. Do not delete the `.mdf` file.
5. Attach `HackEdDB.mdf` from this repository's `App_Data` folder.
6. Run the website again.

To see which file LocalDB is using:

```sql
SELECT DB_NAME(database_id) AS DatabaseName, name AS LogicalName, physical_name
FROM sys.master_files
WHERE physical_name LIKE '%HackEdDB%';
```

To detach an old entry without deleting its file:

```sql
USE master;
ALTER DATABASE [HackEdDB] SET SINGLE_USER WITH ROLLBACK IMMEDIATE;
EXEC sp_detach_db N'HackEdDB';
```

## If challenge or scoreboard tables are missing

Run these scripts in order. They only add missing tables, columns and sample challenges, and are safe to run more than once.

1. `database/repair/repair_challenge_schema.sql`
2. `database/schema/challenges_schema.sql`
3. `database/schema/team_scoreboard_schema.sql`
4. `database/seed-data/challenges_seed.sql`

## Check the tables

```sql
SELECT TABLE_NAME
FROM INFORMATION_SCHEMA.TABLES
WHERE TABLE_TYPE = 'BASE TABLE'
ORDER BY TABLE_NAME;

SELECT ChallengeID, Title, Category, Difficulty, Points, IsActive
FROM dbo.Challenges
ORDER BY ChallengeID;
```
