# Gestion de Déplacement (Business Travel Management)

A Windows desktop application for managing staff business trips (missions). It records travellers, their grades and allowance rates, creates and prints mission orders, calculates the number of allowance units for each trip, and produces the "État des sommes dues" (statement of amounts due) for travel and transport expenses. Mission orders are printed in Arabic; the rest of the interface is in French.

## Features

- **People** ("gens"): add, update and delete travellers (name in French and Arabic, CIN, RIB)
- **Grades**: add grades with their allowance rate (taux) and Arabic label, and update the rate of an existing grade
- **Vehicles**: register the vehicles / means of transport used for missions
- **New mission** ("Nouvelle Déplacement"): select the person and grade, enter the mission type, destination (French and Arabic), departure and return date/time and means of transport
- **Mission order preview and print**: the Arabic mission order (أمر بمهمة) is rendered with an RDLC report before saving
- **Automatic allowance calculation**: the number of allowance units (`nbr_Taux`) is computed from the departure and return times, with an option to override it manually ("Extra Taux")
- **All missions** list: filter by person, edit, delete, print the grid, and archive missions
- **Archive**: view archived missions and restore them ("DésArchiver")
- **Reports** (DevExpress XtraReports)
  - "État des sommes dues pour frais de déplacement et transport" per person: dates, purpose, departure, return, number of units, rate, amount due, transport costs
  - A "Spécial" statement built from the `dbo.spicial` stored procedure
- Notification pop-ups (success, warning, error, info)

## Tech Stack

- C# / .NET Framework 4.6 (Windows Forms)
- Microsoft SQL Server (ADO.NET `SqlClient`), with Dapper 1.50.2
- DevExpress WinForms 20.1 (Grid, Bars, Editors, XtraReports)
- Microsoft Report Viewer (RDLC reports)
- Bunifu UI and XanderUI controls
- Microsoft.Office.Interop.Excel

## Project Structure

```
deplacemment.sln
simpleDatabase7/
├── Program.cs                     # Entry point and database connection
├── acceulle.cs                    # Home window with navigation buttons
├── deplacement.cs                 # New mission form
├── Rdlc_all_deplacement.cs        # Mission order preview, save and allowance calculation
├── ReportMession.rdlc             # Mission order report layout
├── all_deplacement.cs             # List, edit, delete, archive and print missions
├── update_deplacement.cs          # Edit a mission
├── Archive.cs                     # Archived missions
├── Person.cs, update_personne.cs  # Travellers
├── Grade.cs, Update_grade.cs      # Grades and rates
├── vehicules.cs                   # Vehicles
├── Extra Taux.cs                  # Manual allowance override
├── Etat des sommes dues.cs, somme_due_Report.cs   # Statement of amounts due
├── special.cs, spicialReport.cs   # Special statement
├── DGVPrinter.cs                  # DataGridView printing helper
└── Resources/                     # Icons
```

## Getting Started

### Prerequisites

- Windows with Visual Studio
- .NET Framework 4.6
- DevExpress WinForms 20.1 (licensed), Bunifu UI and XanderUI assemblies
- Microsoft SQL Server with the application database (tables `Personne`, `GRADE`, `mission`, `vehicules`, `messionspicialTEST` and the `dbo.spicial` stored procedure). The database script is not included in this repository.

### Build and run

1. Open `deplacemment.sln` in Visual Studio.
2. Restore the NuGet packages listed in `simpleDatabase7/packages.config`.
3. In `simpleDatabase7`, copy `simpleDatabase7/connectionStrings.example.config` to `simpleDatabase7/connectionStrings.config` and put your own SQL Server server, database and credentials in it. `connectionStrings.config` is ignored by git, so the password stays on your machine.
4. Build and run the `simpleDatabase7` project. The application starts on the home window (`acceulle`).

## Usage

1. Create the grades with their rates and register the people who travel.
2. Click **Nouvelle Deplacement**, fill in the mission details and open the preview to check the mission order, then save it.
3. Use the missions list to edit, delete, print or archive missions.
4. Click **ETAT DES SOMMES DUES** to generate the statement of amounts due for a person.
