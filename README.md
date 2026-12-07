# Car Rental Management System — Programming 2 Project 2

A Java Swing desktop application developed using Java and Java Swing. It provides a graphical interface for managing users, vehicles, rentals, returns, and reports. The project integrates the team's six assigned work areas into one complete application.

## Requirements

- JDK 17 or newer
- Windows: run `run.bat` (or compile/run using the commands below)
- No third-party libraries are required.

## Run

From this folder:

```powershell
javac -encoding UTF-8 -d out src\*.java
java -cp out Main
```

On Windows, double-click `run.bat`.

The application creates its `data` directory and text files on first launch.

## Demo Accounts

| Role          | User ID  | Password     |
| ------------- | -------- | ------------ |
| Administrator | `A001` | `admin123` |
| Employee      | `E001` | `emp123`   |
| Customer      | `C001` | `cust123`  |

Change the demo passwords after logging in. Passwords are stored as SHA-256 hashes, not plain text. These are demonstration credentials and should not be reused for real services.

## Integrated Modules

1. **Administrative — User Management:** Administrators can add, edit, list, search, and delete employee/customer accounts. A user who has rental records cannot be deleted.
2. **Administrative — Vehicle and Vehicle Type Management:** Administrators can add, update, search, and delete vehicles and manage vehicle categories.
3. **Vehicle Management:** Users can search vehicles by brand, type, and daily price. Administrators and employees can update vehicle status.
4. **Rental Management — Creation and Cost:** Employees and administrators can create rentals. Rental cost is calculated by multiplying the daily price by the rental duration.
5. **Rental Management — Modification, Return and Validation:** Employees and administrators can modify or cancel active rentals and record returns. Overlapping rental periods for the same vehicle are rejected. A vehicle's current status is synchronized with active rentals.
6. **Reporting and User Management:** Administrators can view rental, fleet, and revenue reports. All roles can log in, log out, and edit their own profiles. Role checks protect administrative and rental actions.

## Data Files

- `data/users.txt` — Accounts and password hashes.
- `data/vehicles.txt` — Vehicle records.
- `data/vehicle_types.txt` — Vehicle categories.
- `data/rentals.txt` — Rental records, including actual return dates.

Records are saved automatically after changes. Back up the `data` folder before replacing or moving the application.

## Notes for the Project Discussion

- All Java classes use the default package and are compiled together.
- The graphical user interface is built using Java Swing.
- **Object-Oriented Programming:** `User` is an abstract class with `Admin`, `Employee`, and `Customer` subclasses that override permission methods (polymorphism). `User.create(...)` implements the factory pattern. The project also includes `Vehicle`, `Rental`, `RentalStatus`, manager/repository classes, and encapsulated fields.
- **Rental Periods:** Rental periods are half-open. A car returned on a date can be picked up again on the same day. Rentals past their expected return date become OVERDUE when Rental Management is opened.
- **Authorization:** The dashboard hides modules a role cannot access. User, vehicle, vehicle-type, vehicle-status, and report classes re-check the session role. The rental window is restricted to employees and administrators.
- **File Handling:** UTF-8 text files are used, with atomic replacement where practical.
- **Demo Data:** Demo data is generated only when a corresponding data file does not already exist.

## Team Contribution Map

Based on the team's six-part task split:

- **Part 1 — Administrative / User Management:** `User`, `Customer`, `UserManager`, `UserManagementGUI`.
- **Part 2 — Administrative / Vehicle and Vehicle Type:** `VehicleAdminFrame`, `VehicleAdminManager`, `VehicleType*`.
- **Part 3 — Vehicle Management:** `VehicleManagementFrame`, `VehicleSearch`, `VehicleStatusManager`.
- **Part 4 — Rental Creation and Cost:** `Rental`, `RentalManager`, `RentalValidator`.
- **Part 5 — Rental Modification, Return and Validation:** `RentalManagementFrame`, `ReturnManager`, `RentalRepository`.
- **Part 6 — Reporting and User:** `ReportingFrame`, `AuthService`, `AppSession`, `LoginFrame`, `DashboardFrame`.

The older `reference/User_Reporting_README.txt` is retained as a historical teammate handoff note. Its statements that integration is still pending describe the earlier source state, not the completed merged source tree.
