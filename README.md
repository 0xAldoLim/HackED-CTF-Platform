# HackEd CTF Platform

HackEd is a web platform for learning cybersecurity by doing. Students work through training modules, then put what they learned into practice on Capture The Flag challenges, alone or in teams, with a live scoreboard.

It was built as a university group project for the Web Application Programming module at Asia Pacific University.

## Features

- **Accounts and dashboard**: register, sign in and track your progress from a member dashboard.
- **Training modules**: browse topics and read lessons before attempting challenges.
- **CTF challenges**: filter challenges by category, open a challenge, submit a flag and get scored instantly. A challenge can only be credited once per player.
- **Teams and scoreboard**: form a team and compare scores on the scoreboard.
- **Blog and announcements**: news and updates for players.
- **Administration**: admins manage challenges, training content and announcements.

## My role

I built the CTF module: challenge listing and detail pages, flag submission and scoring, duplicate-solve protection and the admin tools for managing challenges.

## Tech stack

- ASP.NET Web Forms on .NET Framework 4.8 (C#)
- SQL Server LocalDB
- HTML, CSS and JavaScript

## Run it locally

You need Windows and Visual Studio with the ASP.NET workload.

1. Clone the repository.
2. Open `src/HackEdCTF.Web/HackEdCTF.Web/HackEdCTF.Web.sln` in Visual Studio.
3. Restore NuGet packages if prompted, then build the solution.
4. Run the site with IIS Express.

The database ships with the project at `src/HackEdCTF.Web/HackEdCTF.Web/HackEdCTF.Web/App_Data/HackEdDB.mdf` and attaches automatically through LocalDB.

### If the site will not start

- **"Cannot open database ... the login failed"**: LocalDB may still point at a copy of the database in another folder. Stop IIS Express, run `sqllocaldb stop MSSQLLocalDB`, then in SQL Server Object Explorer detach the old `HackEdDB` entry (do not delete the `.mdf` file) and attach the one from this repository's `App_Data` folder.
- **Build errors after switching folders**: delete the `.vs`, `bin` and `obj` folders next to the solution and project, then rebuild.
- **Challenges are missing**: run `database/repair/repair_challenge_schema.sql`, `database/schema/challenges_schema.sql` and `database/seed-data/challenges_seed.sql` against the database. They only add missing tables and sample challenges and are safe to run more than once.

## Project structure

| Path | Contents |
| --- | --- |
| `src/HackEdCTF.Web/HackEdCTF.Web/HackEdCTF.Web/` | The web application: pages, styles and `Web.config` |
| `.../Challenges`, `.../Training`, `.../Blog`, `.../Member`, `.../Admin` | Pages for each area of the site |
| `.../App_Data/` | The LocalDB database |
| `database/` | Schema, seed and repair scripts |
| `assets/` | Icons, images and wireframes |

## Team

Built by Aldo, Hansen, Archie and Darren.
