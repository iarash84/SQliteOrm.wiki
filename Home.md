# SQliteOrm Project Wiki

[English](#english) | [فارسی](#فارسی) | [README](README.md)

---

# English

## Overview

SQliteOrm is a compact, synchronous SQLite ORM for .NET 8. It maps public properties to table columns, creates tables from entity classes, and provides CRUD, filtering, ordering, relation queries, and parameterized raw SQL.

The current public entry point is the `SqLiteOrm` singleton:

```csharp
using SQliteOrm;

SqLiteOrm.Initialize("application.db");
var db = SqLiteOrm.Instance;
```

`Initialize` must be called before `Instance`. Calling it again replaces the previous singleton configuration.

## Repository structure

```text
SQliteOrm.sln
├── SQliteOrm/
│   ├── SQliteOrm.cs          Main ORM, mapping, SQL, and public API
│   └── SQliteOrm.csproj      .NET 8 library project
├── SQliteOrm.Tests/
│   └── SqLiteOrmTests.cs     Behavioral and regression tests
├── README.md                 API reference and examples
└── WIKI.md                   Architecture and usage guide
```

The implementation is currently concentrated in `SqLiteOrm`. Its main responsibilities are:

```text
Entity class
   │
   ├── Reflection and attribute inspection
   ├── CREATE TABLE generation
   ├── INSERT / UPDATE / DELETE / UPSERT generation
   ├── Dictionary-based query generation
   └── SQLiteDataReader materialization
              │
              ▼
       System.Data.SQLite
```

## Entity mapping

```csharp
using System.ComponentModel.DataAnnotations;
using System.ComponentModel.DataAnnotations.Schema;

public enum UserRole
{
    Member,
    Administrator
}

public sealed class User
{
    [Key]
    public int Id { get; set; }

    [Required]
    [Unique]
    public string Email { get; set; } = string.Empty;

    public string DisplayName { get; set; } = string.Empty;
    public bool IsActive { get; set; }
    public double Credit { get; set; }
    public DateTime CreatedAt { get; set; }
    public UserRole Role { get; set; }
    public string? Nickname { get; set; }

    [NotMapped]
    public string? UiLabel { get; set; }
}
```

Mapping conventions and attributes:

| Rule | Behavior |
| --- | --- |
| Class name | Used as the table name. |
| Property name | Used as the column name. |
| `[Key]` | Creates the primary key; the current implementation uses integer auto-increment semantics. |
| `[Required]` | Adds `NOT NULL`. |
| `[Unique]` | Adds `UNIQUE`. |
| `[NotMapped]` | Excludes the property from persistence while allowing raw-query projection population. |
| `[ForeignKey]` | Adds a SQLite foreign-key clause and optional update/delete actions. |

Create tables during application startup:

```csharp
db.CreateTable<User>();
db.CreateTable<Order>();
```

This executes `CREATE TABLE IF NOT EXISTS`. It does not upgrade an existing schema or provide versioned migrations.

## Insert operations

```csharp
var user = new User
{
    Email = "ada@example.com",
    DisplayName = "Ada",
    IsActive = true,
    CreatedAt = DateTime.UtcNow,
    Role = UserRole.Administrator
};

user.Id = db.Insert(user);
```

The key and `[NotMapped]` properties are excluded from the generated insert. `Insert` returns the SQLite row ID.

Bulk insertion uses one SQLite transaction:

```csharp
db.Insert(new List<User>
{
    new() { Email = "one@example.com", DisplayName = "One" },
    new() { Email = "two@example.com", DisplayName = "Two" }
});
```

If one item fails, the bulk transaction is rolled back.

## Reading and filtering

Read by the conventional `Id` key:

```csharp
User? byId = db.FindById<User>(42);
```

Read by another property:

```csharp
User? byEmail = db.FindOneByKey<User>(x => x.Email, "ada@example.com");
```

Build filters with property-selector dictionaries:

```csharp
var activeAdministrators = db.GetAll<User>(
    conditions: new()
    {
        [x => x.IsActive] = true,
        [x => x.Role] = UserRole.Administrator
    },
    conditionType: LogicalOperator.And,
    orderBy: new()
    {
        [x => x.DisplayName] = SortOrder.ASC
    },
    limit: 20,
    offset: 0);
```

`LogicalOperator.And` requires every condition; `LogicalOperator.Or` accepts any condition. `limit` and `offset` provide SQLite pagination.

Count and existence checks use the same mapped selectors:

```csharp
int total = db.Count<User>();

int active = db.Count<User>(new()
{
    [x => x.IsActive] = true
});

bool exists = db.Exists<User>(x => x.Email, "ada@example.com");
```

## Update, upsert, and delete

Entity updates use `Id` by convention:

```csharp
user.DisplayName = "Ada Lovelace";
db.Update(user);
```

Select another matching property when required:

```csharp
db.Update<User>(x => x.Email, user);
```

Upsert checks a selected property and then inserts or updates:

```csharp
db.Upsert<User>(x => x.Email, user);
```

Delete by `Id` or another selected property:

```csharp
db.Delete<User>(user.Id);
db.Delete<User>(x => x.Email, "obsolete@example.com");
```

The current upsert is application-driven rather than SQLite-native `ON CONFLICT`. Concurrent callers should not treat it as an atomic database upsert.

## Relations and joins

The relation APIs support a main table alias, related table metadata, selected columns, and optional conditions. A single relation can be queried as follows:

```csharp
var orders = db.GetAllWithRelation<Order, User>(
    relationFieldName: nameof(Order.UserId),
    relatedFieldName: nameof(User.DisplayName),
    aliasName: "CustomerName",
    conditions: new()
    {
        [order => order.Status] = "Open"
    });
```

Multi-relation overloads accept dictionaries or tuples describing relation columns, table names, aliases, and projected columns. These APIs are flexible but are not a full LINQ join provider. Review generated SQL carefully when table or alias strings come from dynamic sources.

## Parameterized raw SQL

Use raw SQL when a query is outside the helper API:

```csharp
var users = db.Query<User>(
    "SELECT * FROM \"User\" WHERE \"Credit\" >= @minimum",
    new Dictionary<string, object>
    {
        ["@minimum"] = 100.0
    });
```

Commands and scalar results are also supported:

```csharp
db.ExecuteNonQuery(
    "UPDATE \"User\" SET \"IsActive\" = @active WHERE \"Id\" = @id",
    new Dictionary<string, object>
    {
        ["@active"] = false,
        ["@id"] = 42
    });

int count = db.ExecuteScalar<int>("SELECT COUNT(*) FROM \"User\"");
```

Values are bound through `SQLiteCommand.Parameters`. Never concatenate user input into SQL. Raw table names, column names, aliases, and SQL structure remain the caller's responsibility.

## Foreign keys

```csharp
public sealed class Order
{
    [Key]
    public int Id { get; set; }

    [ForeignKey(nameof(User), OnDelete = "CASCADE", OnUpdate = "RESTRICT")]
    public int UserId { get; set; }

    public decimal Total { get; set; }
}
```

Create referenced tables before dependent tables. SQLite foreign-key enforcement is enabled when the singleton connection is initialized.

## Operational limitations

- The API is synchronous; async methods are not implemented.
- Database configuration is global because the current API uses a singleton.
- Ordinary operations create SQLite connections internally.
- Bulk insert owns a transaction, but there is no first-class public multi-operation transaction session.
- Primary-key convenience methods assume a property named `Id`.
- There is no migration history or versioned migration API.
- Query filters support equality-style dictionary conditions rather than arbitrary expression predicates.
- Relation APIs contain string and tuple metadata.
- The ORM does not provide change tracking, lazy loading, `IQueryable<T>`, logging hooks, interceptors, or custom converters.
- SQLite locking and single-writer behavior still apply.

## Development workflow

Run validation before submitting a change:

```powershell
dotnet build SQliteOrm.sln --configuration Release
dotnet test SQliteOrm.sln --configuration Release --no-build
```

When changing behavior, update tests, `README.md`, and both language sections of this Wiki together.

---

# فارسی

## معرفی

SQliteOrm یک ORM کوچک، همگام و ویژهٔ SQLite برای .NET 8 است. این کتابخانه پراپرتی‌های public را به ستون‌های جدول نگاشت می‌کند و قابلیت ساخت جدول، CRUD، فیلتر، مرتب‌سازی، relation query و SQL خام پارامتری را ارائه می‌دهد.

نقطه ورود عمومی فعلی singleton کلاس `SqLiteOrm` است:

```csharp
using SQliteOrm;

SqLiteOrm.Initialize("application.db");
var db = SqLiteOrm.Instance;
```

پیش از `Instance` باید `Initialize` اجرا شود. اجرای دوبارهٔ `Initialize` تنظیم singleton قبلی را جایگزین می‌کند.

## ساختار repository

```text
SQliteOrm.sln
├── SQliteOrm/
│   ├── SQliteOrm.cs          ORM، نگاشت، SQL و API عمومی
│   └── SQliteOrm.csproj      پروژه کتابخانه برای .NET 8
├── SQliteOrm.Tests/
│   └── SqLiteOrmTests.cs     تست‌های رفتاری و regression
├── README.md                 مرجع API و مثال‌ها
└── WIKI.md                   راهنمای معماری و استفاده
```

پیاده‌سازی فعلی عمدتاً در `SqLiteOrm` متمرکز است:

```text
Entity class
   │
   ├── Reflection و بررسی attributeها
   ├── تولید CREATE TABLE
   ├── تولید INSERT / UPDATE / DELETE / UPSERT
   ├── ساخت query مبتنی بر Dictionary
   └── Materialization از SQLiteDataReader
              │
              ▼
       System.Data.SQLite
```

## نگاشت entity

```csharp
using System.ComponentModel.DataAnnotations;
using System.ComponentModel.DataAnnotations.Schema;

public enum UserRole
{
    Member,
    Administrator
}

public sealed class User
{
    [Key]
    public int Id { get; set; }

    [Required]
    [Unique]
    public string Email { get; set; } = string.Empty;

    public string DisplayName { get; set; } = string.Empty;
    public bool IsActive { get; set; }
    public double Credit { get; set; }
    public DateTime CreatedAt { get; set; }
    public UserRole Role { get; set; }
    public string? Nickname { get; set; }

    [NotMapped]
    public string? UiLabel { get; set; }
}
```

قواعد نگاشت:

| قانون | رفتار |
| --- | --- |
| نام کلاس | نام جدول است. |
| نام پراپرتی | نام ستون است. |
| `[Key]` | primary key را ایجاد می‌کند؛ پیاده‌سازی فعلی semantics عددی auto-increment دارد. |
| `[Required]` | قید `NOT NULL` اضافه می‌کند. |
| `[Unique]` | قید `UNIQUE` اضافه می‌کند. |
| `[NotMapped]` | پراپرتی را از persistence حذف می‌کند، ولی raw query می‌تواند آن را برای projection مقداردهی کند. |
| `[ForeignKey]` | foreign key و actionهای update/delete را می‌سازد. |

جدول‌ها را در startup بسازید:

```csharp
db.CreateTable<User>();
db.CreateTable<Order>();
```

این متد `CREATE TABLE IF NOT EXISTS` اجرا می‌کند و schema موجود را ارتقا نمی‌دهد. نسخه فعلی migration تاریخچه‌دار ندارد.

## Insert

```csharp
var user = new User
{
    Email = "ada@example.com",
    DisplayName = "Ada",
    IsActive = true,
    CreatedAt = DateTime.UtcNow,
    Role = UserRole.Administrator
};

user.Id = db.Insert(user);
```

کلید و پراپرتی `[NotMapped]` از INSERT حذف می‌شوند و خروجی متد row ID تولیدشده توسط SQLite است.

Bulk insert از یک transaction استفاده می‌کند:

```csharp
db.Insert(new List<User>
{
    new() { Email = "one@example.com", DisplayName = "One" },
    new() { Email = "two@example.com", DisplayName = "Two" }
});
```

اگر درج یک item خطا دهد، کل bulk transaction rollback می‌شود.

## خواندن و فیلتر

خواندن با کلید قراردادی `Id`:

```csharp
User? byId = db.FindById<User>(42);
```

خواندن با یک پراپرتی دیگر:

```csharp
User? byEmail = db.FindOneByKey<User>(x => x.Email, "ada@example.com");
```

فیلتر با Dictionary و property selector:

```csharp
var activeAdministrators = db.GetAll<User>(
    conditions: new()
    {
        [x => x.IsActive] = true,
        [x => x.Role] = UserRole.Administrator
    },
    conditionType: LogicalOperator.And,
    orderBy: new()
    {
        [x => x.DisplayName] = SortOrder.ASC
    },
    limit: 20,
    offset: 0);
```

`LogicalOperator.And` همه شرط‌ها و `LogicalOperator.Or` حداقل یکی را لازم دارد. `limit` و `offset` برای pagination هستند.

```csharp
int total = db.Count<User>();

int active = db.Count<User>(new()
{
    [x => x.IsActive] = true
});

bool exists = db.Exists<User>(x => x.Email, "ada@example.com");
```

## Update، Upsert و Delete

Update entity از `Id` قراردادی استفاده می‌کند:

```csharp
user.DisplayName = "Ada Lovelace";
db.Update(user);
```

برای match با پراپرتی دیگر:

```csharp
db.Update<User>(x => x.Email, user);
```

Upsert ابتدا پراپرتی انتخاب‌شده را بررسی می‌کند و سپس insert یا update انجام می‌دهد:

```csharp
db.Upsert<User>(x => x.Email, user);
```

```csharp
db.Delete<User>(user.Id);
db.Delete<User>(x => x.Email, "obsolete@example.com");
```

Upsert فعلی از `ON CONFLICT` اتمیک SQLite استفاده نمی‌کند؛ بنابراین در concurrency نباید آن را upsert اتمیک دیتابیس در نظر گرفت.

## Relation و Join

API رابطه یک alias برای جدول اصلی، metadata جدول مرتبط، ستون‌های انتخابی و شرط‌های اختیاری می‌گیرد:

```csharp
var orders = db.GetAllWithRelation<Order, User>(
    relationFieldName: nameof(Order.UserId),
    relatedFieldName: nameof(User.DisplayName),
    aliasName: "CustomerName",
    conditions: new()
    {
        [order => order.Status] = "Open"
    });
```

Overloadهای چند رابطه از Dictionary یا tuple برای نام جدول، ستون رابطه، alias و projection استفاده می‌کنند. این API یک LINQ join provider کامل نیست. اگر نام جدول یا alias به‌شکل پویا تولید می‌شود، SQL نهایی را دقیق بررسی کنید.

## SQL خام پارامتری

```csharp
var users = db.Query<User>(
    "SELECT * FROM \"User\" WHERE \"Credit\" >= @minimum",
    new Dictionary<string, object>
    {
        ["@minimum"] = 100.0
    });
```

Command و scalar نیز پشتیبانی می‌شوند:

```csharp
db.ExecuteNonQuery(
    "UPDATE \"User\" SET \"IsActive\" = @active WHERE \"Id\" = @id",
    new Dictionary<string, object>
    {
        ["@active"] = false,
        ["@id"] = 42
    });

int count = db.ExecuteScalar<int>("SELECT COUNT(*) FROM \"User\"");
```

مقدارها از `SQLiteCommand.Parameters` عبور می‌کنند. ورودی کاربر را هرگز به متن SQL نچسبانید. امنیت ساختار SQL خام، نام جدول، نام ستون و alias بر عهده caller است.

## Foreign key

```csharp
public sealed class Order
{
    [Key]
    public int Id { get; set; }

    [ForeignKey(nameof(User), OnDelete = "CASCADE", OnUpdate = "RESTRICT")]
    public int UserId { get; set; }

    public decimal Total { get; set; }
}
```

جدول مرجع را قبل از جدول وابسته بسازید. هنگام initialize شدن singleton، foreign-key enforcement در SQLite فعال می‌شود.

## محدودیت‌های عملیاتی

- API همگام است و async method ندارد.
- به‌دلیل singleton بودن API، تنظیم دیتابیس global است.
- عملیات عادی connection را داخل ORM ایجاد می‌کنند.
- Bulk insert transaction دارد، اما transaction session عمومی برای ترکیب چند عملیات وجود ندارد.
- متدهای convenience کلید اصلی پراپرتی `Id` را فرض می‌کنند.
- migration تاریخچه‌دار و versioned وجود ندارد.
- فیلترها equality-based و مبتنی بر Dictionary هستند، نه expression predicate عمومی.
- API relation شامل string و tuple است.
- change tracking، lazy loading، `IQueryable<T>`، logging hook، interceptor و custom converter وجود ندارد.
- محدودیت locking و single-writer بودن SQLite همچنان برقرار است.

## روند توسعه

پیش از ارسال تغییر:

```powershell
dotnet build SQliteOrm.sln --configuration Release
dotnet test SQliteOrm.sln --configuration Release --no-build
```

با هر تغییر رفتاری، تست‌ها، `README.md` و هر دو بخش زبانی این Wiki را هم‌زمان به‌روزرسانی کنید.
