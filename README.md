# 📚 Library Management System

> A layered C# console application for running a small library: books, categories, members, borrowing, fines, and reports. Built on **.NET 10**, **Entity Framework Core**, and **SQL Server**.

![C#](https://img.shields.io/badge/C%23-239120?style=for-the-badge&logo=c-sharp&logoColor=white)
![.NET](https://img.shields.io/badge/.NET%2010-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)
![EF Core](https://img.shields.io/badge/EF%20Core%2010-339933?style=for-the-badge&logo=entity-framework&logoColor=white)
![SQL Server](https://img.shields.io/badge/SQL%20Server-CC2927?style=for-the-badge&logo=microsoft-sql-server&logoColor=white)
![License: MIT](https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge)

---

## 📑 Table of Contents

- [Overview](#-overview)
- [Features](#-features)
- [Business Rules](#-business-rules)
- [Architecture](#️-architecture)
- [Database Schema](#️-database-schema)
- [Project Structure](#-project-structure)
- [Getting Started](#️-getting-started)
- [Usage](#-usage)
- [Configuration](#-configuration)
- [Requirements Document](#-requirements-document)
- [License](#-license)

---

## 📖 Overview

Librarians use this console app to manage the full lifecycle of a library collection: cataloguing books into categories, registering members, checking books out and in, applying late fines, and pulling usage reports.

The project is built in clear layers. Entities hold their own validation, repositories wrap all EF Core data access, a Unit of Work commits changes, and management classes drive each console menu. Everything is connected through `Microsoft.Extensions.DependencyInjection`.

---

## ✨ Features

### 📕 Book Management
- Add, update, delete, and view books (by ID or the full list, with category)
- Update books field by field: title, author, published year, price, or category
- **Search & filter** in one flow:
  - Title contains a search term
  - Price above or below a value
  - Published after a given year
  - Sort by title, price ascending, or price descending
- Books can only be added after at least one category exists

### 🗂️ Category Management
- Add, update, delete, and list categories
- View a category together with all its books
- Category names must be unique
- **Find the most popular category** based on borrowing history

### 👤 Member Management
- Add, update (name / email / phone), delete, and list members
- View a member with their borrowing records
- **Search members** by name, email, or both

### 🔄 Borrowing Management
- Borrow and return books
- Borrowing history per **member** and per **book**
- Currently borrowed books
- Currently available books
- Books that have **never** been borrowed
- Members who currently have books out

### 📊 Reports
| Report | What it shows |
| --- | --- |
| Most Borrowed Books | Books ranked by how many times they were borrowed |
| Books Per Category | Number of books in each category |
| Average Book Price | Average price across the whole collection |
| Most Active Members | Members ranked by how many borrowings they made |

All reports run as LINQ queries (`GroupBy`, `Count`, `Average`, `OrderByDescending`) translated by EF Core into SQL.

---

## 📏 Business Rules

All limits are defined in one place, [`Constants.cs`](LibraryManagementSystem/LibraryManagementSystem/Constants.cs):

| Rule | Value |
| --- | --- |
| Loan period | **15 days** |
| Late fine | **$5 per extra day** |
| Max active borrowings per member | **10 books** |
| Max book title length | 200 characters |
| Max name length | 100 characters |
| Max email length | 150 characters |
| Phone number length | 11 digits |

Borrowing is validated before it is saved:
- ✅ The member must exist
- ✅ The member must have fewer than 10 books currently borrowed
- ✅ The book must exist
- ✅ The book must not already be borrowed by someone else
- ✅ A book that has already been returned cannot be returned again

When a book is borrowed, the app shows the price, the due date, and the daily fine. When it is returned, the app calculates any fine owed.

---

## 🏗️ Architecture

```
┌──────────────────────────────┐
│        Program.cs            │  Main menu + DI container setup
└──────────────┬───────────────┘
               │
┌──────────────▼───────────────┐
│        Managements/          │  One class per menu (Book, Category,
│   (presentation + workflow)  │  Member, Borrowing, Report)
└──────────────┬───────────────┘
               │ depends on interfaces
┌──────────────▼───────────────┐
│  Interfaces/  ◄── Repositories/   Generic Repository<T> + specific
│  IRepositories, IUnitOfWork  │    repositories + UnitOfWork
└──────────────┬───────────────┘
               │
┌──────────────▼───────────────┐
│  Data/ApplicationDbContext   │  EF Core context, Fluent API
│  Data/Configuration/         │  configurations, seed data
└──────────────┬───────────────┘
               │
          SQL Server
```

**Patterns and techniques used**
- **Repository pattern**: a generic `Repository<T>` base plus `BookRepository`, `CategoryRepository`, `MemberRepository`, and `BorrowingRepository` for entity-specific queries
- **Unit of Work**: a single `SaveChangesAsync()` commit point
- **Dependency Injection**: repositories registered as scoped, management classes as transient
- **Rich entities**: entities create and update themselves through methods like `Book.Create(...)` and `UpdateTitle()`, so validation stays with the data it protects
- **DTOs**: reports and history views project into lightweight DTOs instead of loading full entity graphs
- **Fluent API configuration**: one configuration class per entity under `Data/Configuration`
- **Async/await** across all database operations

---

## 🗄️ Database Schema

```
┌────────────┐ 1      * ┌──────────────┐ *      1 ┌────────────┐
│  Category  │──────────│     Book     │──────────│            │
├────────────┤          ├──────────────┤          │            │
│ Id         │          │ Id           │          │            │
│ Name       │          │ Title        │          │            │
└────────────┘          │ Author       │          │            │
                        │ Price        │ 1        │            │
                        │ PublishedYear│────┐     │            │
                        │ CategoryId   │    │     │            │
                        └──────────────┘    │ *   │            │
                                     ┌──────▼──────────┐       │
┌────────────┐ 1                   * │   Borrowing     │       │
│   Member   │───────────────────────├─────────────────┤       │
├────────────┤                       │ Id              │       │
│ Id         │                       │ BookId          │       │
│ Name       │                       │ MemberId        │       │
│ Email      │                       │ BorrowDate      │       │
│ Phone      │                       │ ReturnDate (null│= out) │
└────────────┘                       └─────────────────┘
```

- A **Category** has many **Books**; each Book belongs to one Category.
- A **Member** has many **Borrowings**; each Borrowing links one Member to one Book.
- `ReturnDate` is `NULL` while the book is still checked out.

### 🌱 Seed Data
The included migration fills the database with sample data so you can try every feature right away:

| Entity | Records |
| --- | --- |
| Categories | 10 |
| Members | 20 |
| Books | 50 |
| Borrowings | 100 |

---

## 📁 Project Structure

```
Library_Management_System/
├── LibraryManagementSystem/
│   ├── LibraryManagementSystem.slnx
│   └── LibraryManagementSystem/
│       ├── Data/
│       │   ├── Configuration/          # Fluent API entity configurations
│       │   └── ApplicationDbContext.cs # DbContext + seed data
│       ├── Dtos/
│       │   ├── BorrowingDtos/
│       │   ├── CategoryDtos/
│       │   └── MemberDtos/
│       ├── Entities/
│       │   ├── Entity.cs               # Base entity (Id)
│       │   ├── Book.cs
│       │   ├── Borrowing.cs
│       │   ├── Category.cs
│       │   └── Member.cs
│       ├── Interfaces/
│       │   ├── IRepositories/
│       │   └── IUnitOfWork.cs
│       ├── Managements/                # Console menus & workflows
│       │   ├── BookManagement.cs
│       │   ├── BorrowingManagement.cs
│       │   ├── CategoryManagement.cs
│       │   ├── MemberManagement.cs
│       │   └── ReportManagement.cs
│       ├── Migrations/
│       ├── Repositories/
│       │   ├── Repository.cs           # Generic base repository
│       │   ├── BookRepository.cs
│       │   ├── BorrowingRepository.cs
│       │   ├── CategoryRepository.cs
│       │   ├── MemberRepository.cs
│       │   └── UnitOfWork.cs
│       ├── Constants.cs                # Business rule limits
│       ├── Program.cs                  # Entry point + DI registration
│       └── appsettings.json            # Connection string
├── Library_Management_System_Final_Project.pdf
├── LICENSE
└── README.md
```

---

## ⚙️ Getting Started

### Prerequisites
- [.NET 10 SDK](https://dotnet.microsoft.com/download)
- [SQL Server](https://www.microsoft.com/en-us/sql-server/sql-server-downloads) (Express or LocalDB also work)
- Visual Studio 2022+ / VS Code / Rider

### 1. Clone the repository
```bash
git clone https://github.com/omargomah/Library_Management_System.git
cd Library_Management_System/LibraryManagementSystem
```

### 2. Configure the connection string
Edit `LibraryManagementSystem/appsettings.json`. The default connects to a local SQL Server instance (`.`) with Windows authentication:

```json
{
  "ConnectionStrings": {
    "Default": "Data Source=.;Initial Catalog=LibraryMangmentSystemDB;Integrated Security=True;Encrypt=True;Trust Server Certificate=True"
  }
}
```

> 💡 Using SQL Server Express? Change `Data Source=.` to `Data Source=.\SQLEXPRESS`.
> Using LocalDB? Use `Data Source=(localdb)\MSSQLLocalDB`.

### 3. Create the database and load the seed data

**Visual Studio (Package Manager Console):**
```powershell
Update-Database
```

**. NET CLI:**
```bash
dotnet tool install --global dotnet-ef   # once, if not installed
dotnet ef database update --project LibraryManagementSystem
```

### 4. Run
```bash
dotnet run --project LibraryManagementSystem
```
Or press **F5** in Visual Studio.

---

## 💻 Usage

> ⚠️ **Use the numeric keypad (NumPad) to choose menu options.** Menus read single key presses, and most of them only respond to NumPad keys. The top-row number keys are used only inside the *Update Member* sub-menu.

### Main Menu
```
=================================
    Library Management System
=================================
1. Book Management
2. Category Management
3. Member Management
4. Borrowing Management
5. Reports
6. Exit

Select an option:
```

### Sub-menus at a glance

| Book | Category | Member | Borrowing | Reports |
| --- | --- | --- | --- | --- |
| 1 Add | 1 Add | 1 Add | 1 Borrow book | 1 Most borrowed books |
| 2 Update | 2 Update | 2 Update | 2 Return book | 2 Books per category |
| 3 Delete | 3 Delete | 3 Delete | 3 Member history | 3 Average book price |
| 4 Get by ID | 4 Get by ID (with books) | 4 Get by ID | 4 Book history | 4 Most active members |
| 5 Get all | 5 Get all | 5 Get all | 5 Currently borrowed | 5 Back |
| 6 Search & filter | 6 Most popular category | 6 Search by name/email | 6 Currently available | |
| 7 Back | 7 Back | 7 Back | 7 Never borrowed | |
| | | | 8 Members with books out | |
| | | | 9 Back | |

### Example: borrowing a book
```
--- Borrow Book ---
Enter the member Id: 3
Enter the book Id: 12
The Price of book is 45$ and you should return it before 1/3/2027 on each extra day we will take 5$

book borrow success
```

### Input safety
- IDs and numbers are re-prompted until they are valid
- Unknown IDs show a red error message instead of crashing
- Delete actions ask for `y/n` confirmation
- Every action returns you to its menu when it finishes

---

## 🔧 Configuration

To change library policy, edit `Constants.cs`. No other code changes are needed:

```csharp
public const int MaxAllowedDaysToBorrowBook = 15;                 // loan period
public const double FinePerDay = 5;                               // $ per late day
public const int MaXNumberOfActiveBorrowingBookMemberCanHas = 10; // borrow cap
```

---

## 📄 Requirements Document

The original project specification is included as
[`Library_Management_System_Final_Project.pdf`](Library_Management_System_Final_Project.pdf).

---

## 🛣️ Possible Improvements
- Accept both top-row and NumPad number keys in every menu
- Add a unit test project for repositories and business rules
- Add a soft-delete / archive option for members with borrowing history
- Export reports to CSV

---

## 👨‍💻 Author

**Omar Gomaa** · [@omargomah](https://github.com/omargomah)

---

## 📜 License

This project is licensed under the [MIT License](LICENSE).
