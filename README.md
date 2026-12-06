# Driving and Vehicle Licensing Department (DVLD) Management System

A C# Windows Forms application for managing people, users, driving-license applications, test appointments, drivers, and local and international driving-license services, backed by SQL Server and ADO.NET.

## Description

The Driving and Vehicle Licensing Department (DVLD) Management System is a desktop application developed using C#, .NET Framework 4.8, Windows Forms, N-Tier Architecture, ADO.NET, and SQL Server.

The application was created primarily for learning and practicing database-driven application development. It brings together people and user management, driving-license application workflows, test scheduling and evaluation, and several license-related services. The implementation reflects the project's learning purpose and should not be considered production-ready software.

## Technologies and Tools

- C#
- .NET Framework 4.8
- Windows Forms
- ADO.NET (`System.Data.SqlClient`)
- Microsoft SQL Server
- T-SQL
- Visual Studio
- SQL Server Management Studio (SSMS)

## Features

### Authentication and User Management

- Authenticate users using a username and password.
- Remember the username and password between application sessions.
- Create, view, update, filter, and delete user accounts.
- Activate or deactivate user accounts.
- View the current user's information.
- Change the current user's password or another user's password.

### People Management

- Add, edit, find, view, and delete people records.
- Filter people by identifiers and personal-information fields.
- Store personal information including national number, name, date of birth, gender, nationality, phone number, email, address, and image path.
- Select and remove a person's image.

### Local Driving License Applications

- Create a new local driving-license application for an existing person.
- Select a license class and create the corresponding application.
- View and filter local driving-license applications.
- View application details and the applicant's information.
- Edit eligible new applications.
- Cancel or delete eligible new applications.
- View the applicant's license history.

### Test Scheduling and Evaluation

- Schedule appointments for the three required test types:
  - Vision Test
  - Written (Theory) Test
  - Practical (Street) Test
- Record a test result as Pass or Fail and add notes.
- View test appointments and their results.
- Schedule another attempt when a test has not been passed.
- Enforce the required test sequence: the applicant must pass the vision test before the written test, and pass the written test before the street test.

### Driving License Services

- Issue a local driving license for the first time after all three required tests have been passed.
- View issued license information and a person's license history.
- Renew an existing local driving license.
- Issue an international driving license to an eligible driver with a qualifying local license.
- Issue a replacement for a lost or damaged driving license.
- Detain a driving license and record the applicable fine.
- Release a detained driving license.
- View and filter driver records.
- View and manage detained-license records.

### Reference Data Management

- View and update application types and their fees.
- View and update test types, descriptions, and fees.
- Retrieve country and license-class information used throughout the application.

## Application Workflow

The main local driving-license process follows these steps:

1. **Register or select a person.** Create a person record or locate an existing person in the system.
2. **Create a local driving-license application.** Select the applicant and the requested license class. The application records its date, fees, status, and creating user.
3. **Schedule the vision test.** Create an appointment and record the result.
4. **Schedule the written test.** This step becomes available after the applicant passes the vision test.
5. **Schedule the practical street test.** This step becomes available after the applicant passes the written test.
6. **Issue the first local license.** Once all three tests have been passed, the system allows the first local driving license to be issued and creates the associated driver/license records.
7. **Manage subsequent license services.** Depending on the existing license, the user can renew it, request a lost/damaged replacement, apply for an international license, or detain and later release it.

The application also supports managing people, users, drivers, local and international license applications, test appointments, application types, test types, and detained licenses.

## Screenshots

### Login and Main Interface

|                  Login Screen                   |                    Main Interface                     |
| :---------------------------------------------: | :---------------------------------------------------: |
| ![DVLD login screen](Screenshots/LoginPage.png) | ![DVLD main interface](Screenshots/MainInterface.png) |

### People and Driver Records

|                              Driver List and Filtering                              |
| :---------------------------------------------------------------------------------: |
| ![Driver list with filtering options](Screenshots/ListDriversWithFilterAndList.png) |

### Local Driving License Applications

|                         New Local Driving License Application                          |                             Local Driving License Applications                              |
| :------------------------------------------------------------------------------------: | :-----------------------------------------------------------------------------------------: |
| ![New local driving license application](Screenshots/IssueLocalLicenseApplication.png) | ![Local driving license applications list](Screenshots/LocalDrivingLicenseApplications.png) |

|                          Updating a Local Driving License Application                          |                               First-Time License Issuance                               |
| :--------------------------------------------------------------------------------------------: | :-------------------------------------------------------------------------------------: |
| ![Updating a local driving license application](Screenshots/LocalLicenseApplicationIssued.png) | ![Issuing a driving license for the first time](Screenshots/IssuedLicenseFirstTime.png) |

### Test Scheduling

|                                Vision Test Appointment                                 |                                     Street Test Appointment After Passing the Previous Tests                                      |
| :------------------------------------------------------------------------------------: | :-------------------------------------------------------------------------------------------------------------------------------: |
| ![Scheduling a vision test appointment](Screenshots/ScheduleVisionTestAppointment.png) | ![Scheduling a street test after passing the vision and written tests](Screenshots/ScheduleStreetTestAfterPassingFirst2Tests.png) |

### Additional License Services

|                                 International License                                  |                                   Lost or Damaged License Replacement                                   |
| :------------------------------------------------------------------------------------: | :-----------------------------------------------------------------------------------------------------: |
| ![Issuing an international driving license](Screenshots/IssueInternationalLicense.png) | ![Replacing a lost or damaged driving license](Screenshots/IssueReplacementForDamagedOrLostLicense.png) |

|                          Releasing a Detained License                           |
| :-----------------------------------------------------------------------------: |
| ![Releasing a detained driving license](Screenshots/ReleaseDetainedLicense.png) |

### User and Reference Data Management

|                     Change Password                     |                                        Manage Application Types                                        |
| :-----------------------------------------------------: | :----------------------------------------------------------------------------------------------------: |
| ![Change password form](Screenshots/ChangePassword.png) | ![Manage and update application types](Screenshots/ManageApplicationTypesAndUpdateApplicationType.png) |

### Database Design

|                     Final Relational Database Schema                     |
| :----------------------------------------------------------------------: |
| ![DVLD relational database schema](Screenshots/DVLDRelationalSchema.png) |

## Architecture and Project Structure

The solution uses a three-layer organization:

| Project           | Responsibility                                                                         |
| ----------------- | -------------------------------------------------------------------------------------- |
| `DVLD`            | Presentation layer: Windows Forms, screens, user controls, and application navigation. |
| `DVLD_Buisness`   | Business layer: business objects, application rules, and coordination of workflows.    |
| `DVLD_DataAccess` | Data access layer: SQL Server connectivity and database queries using ADO.NET.         |

The Visual Studio solution is located at:

`DVLD/DVLD.sln`

The spelling `DVLD_Buisness` is retained in the project folder and project references. Keep this folder name and the relative folder layout unchanged when cloning or moving the solution.

## Database

The application uses a SQL Server database named `DVLD`.

The repository contains two ways to inspect and set up the database:

- `Database/DVLD_FullDatabase.sql` — a consolidated script that creates the database, its schema, views, constraints, and sample data.
- `Database/SQL Files/` — individual scripts for the database settings, 14 tables, and 5 views. These scripts make it easier to review database objects separately.
- `Database/DVLD.bak` — a SQL Server database backup that can be restored through SSMS.

The Data Access Layer uses ADO.NET classes such as `SqlConnection`, `SqlCommand`, and `SqlDataReader`, along with parameterized SQL commands. The supplied code and SQL scripts do not define or call stored procedures; database queries are issued from the Data Access Layer.

## Database Setup

### Option 1: Run the Full Database Script (Recommended)

1. Install SQL Server 2019 or later and open SQL Server Management Studio (SSMS).
2. Open `Database/DVLD_FullDatabase.sql`.
3. Execute the script using an account that has permission to create databases and database objects.
4. The script creates the `DVLD` database, its tables and views, relationships and constraints, and the included sample records.

> The script starts with `CREATE DATABASE [DVLD]`. Run it on an instance where a database named `DVLD` does not already exist. Back up or rename an existing database before using the script; it is not an incremental migration script.

### Option 2: Restore the Database Backup

The repository also includes:

`Database/DVLD.bak`

To restore it:

1. Open SSMS and connect to SQL Server 2022 or later.
2. Right-click **Databases** and select **Restore Database**.
3. Select **Device**, browse to `DVLD.bak`, and select it as the backup source.
4. On the **Files** page, review the restore paths and use **Relocate all files to folder** (or manually change the MDF/LDF destinations) if the paths do not exist on your machine.
5. Restore the database as `DVLD`.

> The included backup metadata points to the original machine's SQL Server data directory. The restore paths may need to be changed. The backup was produced by SQL Server 2022; SQL Server backups cannot be restored to an earlier SQL Server version. Use the full `.sql` script if you need to set up the database on SQL Server 2019.

Use **one** setup method, not both.

## Connection String Configuration

The connection string is defined in:

`DVLD_DataAccess/clsDataAccessSettings.cs`

The supplied connection string is:

```csharp
public static string ConnectionString =
    "Server=.;Database=DVLD;Integrated Security=True;TrustServerCertificate=True;";
```

Change `Server=.` to match your local SQL Server instance. For example, SQL Server Express commonly uses `Server=.\\SQLEXPRESS;`.

The application uses Windows Authentication in the supplied configuration. No `App.config` connection-string entry is used; modify `clsDataAccessSettings.cs` and rebuild the solution.

## Demo Login

Use the following account to sign in after setting up the included database:

| Username | Password |
| -------- | -------- |
| `user4`  | `1234`   |

This is a demonstration account from the sample database and must only be used for local testing.

## How to Clone and Run

### Prerequisites

- Windows.
- Visual Studio 2022 with the **.NET desktop development** workload.
- The .NET Framework 4.8 Developer Pack / targeting pack.
- SQL Server 2019 or later when using the full SQL installation script.
- SQL Server 2022 or later when restoring the supplied `.bak` backup.
- SQL Server Management Studio (SSMS), recommended for database setup.

### Clone the Repository

```bash
git clone https://github.com/HeshamSallem510/Driving-License-Management-System.git
cd Driving-License-Management-System
```

### Build and Run

1. Set up the `DVLD` database using one of the methods described above.
2. Update the connection string in `DVLD_DataAccess/clsDataAccessSettings.cs` to point to your SQL Server instance.
3. Open `DVLD/DVLD.sln` in Visual Studio.
4. Allow Visual Studio to load the three projects and their relative project references.
5. Set `DVLD` as the startup project if it is not already selected.
6. Build the solution and run the application.
7. Sign in using the demo credentials above.

The repository includes the solution, all three project files, C# source files, Windows Forms Designer files, `.resx` resources, and image resources referenced by the forms. The project references use relative paths, so preserve the repository's folder structure.

## Current Scope and Known Limitations

This project was developed for practice and is not intended to be production-ready.

- The **Vehicle Licenses Services** menu item is a placeholder and is not implemented.
- The People menu's send-email and phone-call actions are also placeholders.
- The user model supports active/inactive accounts, but the supplied code does not implement a role/permission system.
- The database stores user passwords as plain text, and the login query compares the supplied password directly with the database value. This is not suitable for real accounts.
- The Remember Me feature writes the username and password to a local `data.txt` file without encryption. The `.gitignore` excludes this file to help prevent accidental commits, but it should not be used with real credentials.
- The application uses Windows Authentication and a locally configured SQL Server connection string; each user must configure their own SQL Server instance.
- Some UI operations and exception-handling paths could be made more robust. The project reflects its original learning and practice scope.

The database and screenshots should contain fictional demonstration data only. Review and anonymize names, national numbers, dates of birth, phone numbers, email addresses, and addresses before making the repository public.

## What This Project Helped Me Practice

- Designing and implementing a relational SQL Server database.
- Writing T-SQL table definitions, primary and foreign keys, constraints, default values, and views.
- Organizing a Windows Forms solution into Presentation, Business, and Data Access layers.
- Using ADO.NET to connect to SQL Server and execute parameterized queries.
- Working with `SqlConnection`, `SqlCommand`, `SqlDataReader`, and `DataTable`.
- Mapping database records to business objects and coordinating business operations.
- Implementing CRUD operations and filtering data in Windows Forms.
- Building reusable Windows Forms controls and multi-step application forms.
- Modeling application statuses and validation rules.
- Designing a multi-stage workflow with sequential tests and eligibility checks.
- Managing driving-license issuance, renewals, replacements, international licenses, detention, and release.
- Working with SQL Server backup/restore and database installation scripts.
- Maintaining a multi-project Visual Studio solution with relative project references.

## Author

**Hesham Sallem**

GitHub: [HeshamSallem510](https://github.com/HeshamSallem510)
