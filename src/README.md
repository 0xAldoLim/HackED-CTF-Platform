# Source

The HackEd web application, an ASP.NET Web Forms project on .NET Framework 4.8.

Open `HackEdCTF.Web/HackEdCTF.Web.sln` in Visual Studio to build and run it. Inside `HackEdCTF.Web/HackEdCTF.Web/`:

| Folder | Pages |
| --- | --- |
| `Challenges/` | Challenge list, challenge details and flag submission |
| `Training/` | Training modules and lessons |
| `Member/` | Member dashboard, profile and team pages |
| `Blog/` | Blog posts and announcements |
| `Admin/` | Admin tools for challenges, training content and announcements |
| `App_Data/` | The SQL Server LocalDB database |
| `css/` | Site styles |

`Web.config` holds the database connection string, which points at `App_Data/HackEdDB.mdf` relative to the project.
