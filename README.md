# Event Management System
> A comprehensive event administration and booking platform for colleges to manage seat allocations and issue digital QR tickets.

## 🔗 Demo
<!-- Add live link or demo video here -->
<!-- Add screenshots here -->

## 📋 Description
The Event Management System solves the complex challenge of coordinating college events by centralizing scheduling, ticketing, and seat assignments into one streamlined platform. College administrators use it to define events and physical floor plans, while students use it for transparent seat selection and seamless ticket purchasing. What makes this project stand out is the real-time digital ticket generation equipped with QR codes for effortless verification at college venues.

## ⚙️ Tech Stack
![ASP.NET MVC](https://img.shields.io/badge/ASP.NET_MVC-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)
![C#](https://img.shields.io/badge/C%23-239120?style=for-the-badge&logo=c-sharp&logoColor=white)
![Entity Framework](https://img.shields.io/badge/Entity_Framework-690081?style=for-the-badge&logo=.net&logoColor=white)
![SQL Server](https://img.shields.io/badge/SQL_Server-CC292B?style=for-the-badge&logo=microsoft-sql-server&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-563D7C?style=for-the-badge&logo=bootstrap&logoColor=white)

## ✨ Features
- **Role-based Portals**: Dedicated access modules and interfaces separated for Students and College Administrators.
- **Dynamic Event Creation**: Admins can define events, configure specific venue layouts (rows and maximum capacities), and outline pricing models.
- **Interactive Seat Selection**: Students can visually browse available events, view mapped capacities, and specify their preferred seats.
- **Instant QR-Code Tickets**: Automatically generates personalized, downloadable digital tickets containing seat data, pricing, and a verification QR code via ZXing.
- **Centralized Dashboard Tracking**: Complete tracking for users to review their booking history, manage transaction totals, and stay updated on event timelines.

## 🔄 How It Works

1. Student registers or logs in with their verified mobile number.
2. College Admin logs into the portal to create an event, allocating venue layouts, pricing per seat, and dates.
3. Student browses available events happening at their associated college.
4. Student selects an event and explicitly picks their preferred seat combinations using the interactive layout tool.
5. Application computes the total ticket cost and provisions the booking record in the database upon confirmation.
6. The system instantly generates a customized digital ticket embedded with a ZXing QR Code summarizing the assignment.
7. Student presents the QR-coded ticket on their device at the venue for verification.

User Login → Browse Events → Select Details/Seats → Book Ticket → System Updates DB → Generate QR-Code Ticket

## 📁 Project Structure
- `App_Start/` — Application configuration including routing logic (`RouteConfig.cs`) and filter pipelines.
- `Controllers/` — C# controllers managing HTTP endpoints and business logic (e.g., `TicketController`, `BookingInfoController`).
- `Models/` — Entity Framework Code-First data models representing SQL structures via EDMX file.
- `Views/` — Razor `.cshtml` files managing the frontend HTML rendering and view layouts.
- `Content/` — Static CSS assets, primarily centering around configured Bootstrap UI.
- `Scripts/` — Static JavaScript assets containing Bootstrap and Highcharts libraries.
- `DB1/` — Repository directory holding developmental local database backups (`.bak` files).

## 🚀 Getting Started

### Prerequisites
List what needs to be installed:
- .NET Framework 4.8 
- Visual Studio 2022 (or 2019)
- Microsoft SQL Server (LocalDB or full instance for database hosting)

### Installation
1. Clone the repository:
   ```bash
   git clone https://github.com/kumarlalit79/Event_Management_System_Latest.git
   ```
2. Open the solution file `Event_Management_System_Latest.sln` inside Visual Studio.
3. Open `Web.config` inside the `Event_Management_System` directory and locate the `<connectionStrings>` block.
4. Adjust the connection string to target your localized SQL instance.
5. Restore NuGet packages and rebuild the solution.
6. Update the Database using the Package Manager Console (`Update-Database`) OR restore the provided SQL backup from the `DB1/` directory.
7. Press `F5` or click "Start" to compile and launch the application.

### Environment Variables
| Variable | Description | Example |
| -------- | ----------- | ------- |
| `Event_Management_SystemEntities` | Main SQL Server ADO.NET Connection String configured in Web.config | `data source=.\SQLEXPRESS;initial catalog=Event_Management_System;integrated security=True;` |

## 🔌 API Endpoints
*(Core AJAX / JSON Endpoints used internally by the MVC Application)*

| Method | Route | Description |
| ------ | ----- | ----------- |
| GET | `/BookingInfo/GetSeatDetails` | Fetches capacities and explicitly unbooked seat definitions modeled for an event. |
| POST | `/BookingInfo/AddBookInfo` | Processes a student's ticket purchase and assigns specified seat identifiers. |
| GET | `/BookingInfo/GetSubcat` | Retrieves categorized sub-event venues mapped to an overarching event category ID. |
| GET | `/EventLocationMaster/GetSubcat` | Loads specific venue and event mapping data for admin management tools. |

## 👤 Author
**Lalit Kumar** — GitHub: [kumarlalit79](https://github.com/kumarlalit79)
