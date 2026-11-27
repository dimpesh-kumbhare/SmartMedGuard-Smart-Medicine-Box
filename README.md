# 💊 SmartMedGuard – Smart Medicine Box & Caregiver Dashboard

SmartMedGuard is a smart medication management system designed to help caregivers manage patient information, medicines, medication schedules, and medication adherence through a centralized dashboard.

The project aims to improve medication safety, reduce missed doses, and make medicine management easier through a combination of web-based monitoring and planned IoT integration.

## 🚀 Project Overview

Managing multiple medicines and medication schedules can be challenging, especially for patients who require regular medication and caregiver assistance.

SmartMedGuard provides a centralized platform where caregivers can monitor medication details, track adherence, manage alerts, and view smart medicine box information.

## ✨ Features

### 1. Dashboard
- Overview of medication management.
- Patient and medicine information.
- Quick access to different modules.

### 2. Patient Management
- View patient information.
- Display age, gender, blood group, and contact details.
- Emergency contact information.

### 3. Medicine Management
- Add and manage medicines.
- Store dosage and medication instructions.
- Assign medicines to physical compartments.
- View configured medicines.

### 4. Medication Scheduling
- Create medication schedules.
- Set medicine timings and frequency.
- View active and paused schedules.

### 5. Medication Adherence
- Track taken and missed doses.
- Calculate overall medication adherence.
- View weekly adherence information.

### 6. Alerts & Notifications
- Display medication-related alerts.
- Highlight critical notifications and warnings.
- Monitor important medicine box events.

### 7. Compartment Management
- View medicine box compartments.
- Monitor assigned medicines and remaining quantities.
- Identify empty and occupied compartments.

### 8. Device Status
- Display smart medicine box information.
- View battery, temperature, humidity, and Wi-Fi readings.

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Next.js | Frontend and backend framework |
| React.js | User interface |
| TypeScript | Programming language |
| Tailwind CSS | UI styling |
| Next.js API Routes | Backend APIs |
| Prisma 8 | Database ORM |
| PostgreSQL | Relational database |
| Node.js | JavaScript runtime |
| npm | Package management |

### Planned IoT Integration
- ESP32 microcontroller
- Sensors for medicine box monitoring
- Automated medicine dispensing and compartment monitoring

*Note: Hardware integration is planned as a future enhancement.*

## 🏗️ System Architecture

```text
          Caregiver
              |
              v
      Next.js Dashboard
              |
              v
       Next.js API Routes
              |
              v
           Prisma 8
              |
              v
         PostgreSQL
              |
              v
       Stored Application Data

       Future IoT Integration
              |
              v
            ESP32
              |
              v
           Sensors
```

## 🗄️ Database Structure

The PostgreSQL database contains the following main tables:

| Table | Description |
|---|---|
| Patient | Stores patient information |
| Medicine | Stores medicine details |
| Schedule | Stores medication schedules |
| Adherence | Stores taken and missed dose records |
| Alert | Stores alerts and notifications |
| Device | Stores smart medicine box information |
| Compartment | Stores medicine compartment details |

## 💻 Installation and Setup

### Prerequisites

Install the following before running the project:

- Node.js
- npm
- PostgreSQL
- Visual Studio Code

### Step 1: Clone the repository

```bash
git clone https://github.com/YOUR-USERNAME/SmartMedGuard-Smart-Medicine-Box.git
```

### Step 2: Open the project

```bash
cd SmartMedGuard-Smart-Medicine-Box
```

### Step 3: Install dependencies

```bash
npm install
```

### Step 4: Configure PostgreSQL

Create a PostgreSQL database named:

```sql
CREATE DATABASE smart_medicine_box;
```

### Step 5: Configure environment variables

Create a `.env` file in the project root and add your PostgreSQL connection string:

```env
DATABASE_URL="postgresql://postgres:YOUR_PASSWORD@localhost:5432/smart_medicine_box"
```

Replace `YOUR_PASSWORD` with your local PostgreSQL password.

### Step 6: Configure the database schema

The project uses Prisma 8 and its contract-based database configuration.

If the database schema and migration files are included in the repository, follow the project's Prisma configuration and migration instructions to initialize the database.

### Step 7: Run the development server

```bash
npm run dev
```

Open the application:

```text
http://localhost:3000
```

## 📂 Project Modules

- Dashboard
- Patient Management
- Medicine Management
- Medication Schedule
- Adherence Tracking
- Alerts & Notifications
- Compartments
- Device Status
- Settings
- Help & Support

## 🎯 Project Objectives

- Simplify medication management.
- Help caregivers monitor patient medication schedules.
- Track missed and completed doses.
- Maintain organized patient and medicine records.
- Provide visibility into medicine box status.
- Establish a foundation for future IoT-based automation.

## 🔮 Future Enhancements

- ESP32 hardware integration.
- Automatic medicine dispensing.
- Real-time sensor monitoring.
- Automated medication reminders.
- Caregiver notifications.
- Live synchronization between the medicine box and dashboard.
- Improved analytics and adherence reports.

## 👩‍💻 Developed By

**Vaishnavi Dawange**

B.Tech – Computer Science and Engineering (Data Science)

GitHub: [Dimpesh Kumbhare](https://github.com/dimpesh-kumbhare)
---

⭐ If you find this project interesting, consider giving the repository a star!

**SmartMedGuard – Making Medication Management Smarter and Safer.**
