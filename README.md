# PrimeChip – Setup and Installation Guide

## 1. Project Overview

PrimeChip is an inventory management system built using ASP.NET Core MVC, Entity Framework Core, and Microsoft SQL Server.

This guide explains how to clone or update the project, configure the database, and apply migrations to ensure the application runs correctly.

## 2. Prerequisites

Before running PrimeChip, make sure you have installed:

- Visual Studio 2022
- .NET SDK compatible with the project
- ASP.NET and web development workload
- SQL Server LocalDB
- Entity Framework Core tools
- Git

## 3. Clone the Repository

Clone the repository using Visual Studio or Git:

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

Open the solution or project in Visual Studio.

## 4. Select the Correct Branch

The latest improved system features are available in the `master` branch.

Switch to that branch before running the application:

```bash
git fetch origin
git switch master
git pull origin master
```

Verify your current branch:

```bash
git branch --show-current
```

Expected output:

```text
master
```

## 5. Configure the Database Connection

Open `appsettings.json` and locate the connection string:

```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Server=(localdb)\\MSSQLLocalDB;Database=PrimeChipDb;Trusted_Connection=True;TrustServerCertificate=True;"
  }
}
```

The default configuration uses:

- SQL Server: `(localdb)\MSSQLLocalDB`
- Database name: `PrimeChipDb`
- Authentication: Windows Trusted Connection

**Important:** Each developer normally has their own local SQL Server LocalDB database. Cloning or pulling the repository does not automatically transfer another developer's inventory records.

## 6. Restore NuGet Packages

Open the Visual Studio Terminal in the project directory.

Navigate to the folder containing `PrimeChip.csproj`, then execute:

```bash
dotnet restore
```

Build the project:

```bash
dotnet build
```

## 7. Apply Entity Framework Core Migrations

**IMPORTANT: Complete this step before running the application.**

The `master` branch contains additional database migrations required by the new features.

These migrations include:

| Migration | Description |
|---|---|
| `20261119061629_AddStockMovements` | Creates the StockMovements table and its relationships with Inventories and Vendors. |
| `20261119064141_AddStockMovementProductDetails` | Adds ProductName and Category columns and populates them using existing inventory records. |

### Step 1: Check available migrations

Run:

```bash
dotnet ef migrations list
```

Check whether the migrations are already applied or marked as pending.

### Step 2: Update the database

Run:

```bash
dotnet ef database update
```

This applies all pending migrations to the database configured in the application's connection string.

### Step 3: Verify the database update

Run:

```bash
dotnet ef migrations list
```

Make sure the two migrations above are no longer marked as pending.

You can also verify the new table using SQL Server:

```sql
SELECT TABLE_NAME
FROM INFORMATION_SCHEMA.TABLES
WHERE TABLE_NAME = 'StockMovements';
```

The expected result is:

```text
StockMovements
```

## 8. Important Database Reminders

- Do not delete the existing `PrimeChipDb` database just to fix migration errors.
- Always back up an existing database before applying migrations.
- Do not create duplicate migrations if the required migrations already exist in the repository.
- Always check for pending migrations after pulling a branch containing database changes.
- Existing inventory and vendor records should be preserved when applying the two migrations described above.
- The new `StockMovements` table starts empty. Previous inventory transactions are not automatically reconstructed.
- Each developer's LocalDB database is local to their own machine. Git does not synchronize database records.

### When Pulling New Changes

Whenever teammates introduce new database migrations, execute:

```bash
git pull origin master
dotnet restore
dotnet ef migrations list
dotnet ef database update
```

Only apply migrations after checking the branch and database connection string.

**Note:** Database migrations modify the database, not just the current Git branch. If multiple branches use the same database, schema changes can affect applications running from those branches.

## 9. Running the Application

After completing the setup and database migration steps:

1. Open the PrimeChip solution in Visual Studio.
2. Set PrimeChip as the startup project if necessary.
3. Make sure the correct branch is checked out.
4. Build the solution.
5. Run the application using IIS Express or the configured project profile.

The application should now be ready for use.

---

## Troubleshooting

### Error: Invalid object name 'StockMovements'

**Cause:** The database does not contain the StockMovements table.

**Solution:**

```bash
dotnet ef migrations list
dotnet ef database update
```

### Error: Unable to connect to SQL Server LocalDB

**Cause:** LocalDB may not be installed or running.

**Solution:** Verify that SQL Server LocalDB is installed and that the connection string is correct.

### Error: Migration already exists

**Cause:** The migration may already be included in the project or applied to the database.

**Solution:** Run:

```bash
dotnet ef migrations list
```

Check the migration status before creating or applying additional migrations.

### Error: NuGet package vulnerability warning

**Cause:** A package dependency may have a reported security vulnerability.

**Solution:** Check the affected package and update it to a compatible patched version. Do not permanently suppress security warnings.

---

## 10. Recommended Workflow for Developers

To avoid database and branch-related problems:

1. Pull the latest changes from `master`.
2. Check whether new migrations were added.
3. Restore NuGet packages.
4. Apply pending migrations to your local database.
5. Build and run the application.
6. Test the features before committing changes.

**Remember:** Always coordinate database schema changes with your teammates, especially when multiple developers are working on the same database structure.

---

**PrimeChip Development Team**

