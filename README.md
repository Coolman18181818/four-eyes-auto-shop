# Four Eyes Auto Shop

A desktop management system for a car service centre, written in **Java Swing**. Customers book service appointments, counter staff handle bookings and payments, technicians complete jobs, and the manager oversees staff, prices and reports.

Group assignment for the **Java Programming** module, Asia Pacific University.

![Login screen](docs/screenshot-home.png)

## Roles and features

| Role | Can do |
|---|---|
| **Manager** | Manage staff accounts, set service prices, view all appointments, payments and customer feedback |
| **Counter Staff** | Register customers, create and edit appointments, take payments and print receipts |
| **Technician** | View assigned jobs, mark services complete, add comments |
| **Customer** | View appointments and history, leave feedback |

Services include normal and major service, brake service, engine repair, wheel alignment and more. All data is stored with Java object serialization in `JavaAssignment/datas/*.dat` — sample data is included.

## Tech

Java 21 · Swing · Object serialization (file-based storage)

## Run it

**Eclipse:** *File → Import → Existing Projects into Workspace*, select this folder, then run `Main.java`.

**Command line** (JDK 21+), from the repository root:

```bash
cd JavaAssignment
javac -d out $(find src -name "*.java")
java -cp out Main
```

Run from inside the `JavaAssignment` folder so the app finds `datas/` and `src/Images/`.

### Demo accounts

All demo accounts use the password `123`.

| Role | Email |
|---|---|
| Manager | sam@gmail.com |
| Counter Staff | yuyu@gmail.com |
| Technician | guan@gmail.com |
| Customer | kaw@gmail.com |

## My contributions

I built the **Manager module** (`Forms/ManagerPanel.java` — staff management, service pricing and reports), the manager model class, customer feedback handling and parts of the file storage layer (`Classes/FileManager.java`).

## Team

- Yap Hao Yu — [@Yuyu9487](https://github.com/Yuyu9487)
- Kaw Wen Xuan — Ayatsuki
- Guan Wui Xuan — [@GUANWUIXUAN](https://github.com/GUANWUIXUAN)
- Me — [@Coolman18181818](https://github.com/Coolman18181818)

The full commit history from the original team repository is preserved.
