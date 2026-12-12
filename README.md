# Staffly – Smart Human Resource Management System (HRMS)

**Staffly** is a comprehensive Human Resource Management System (HRMS) designed to streamline and automate essential HR operations within software companies.

The platform provides an integrated solution for managing employees, tracking attendance, processing payroll, organizing projects, and handling recruitment workflows. It also incorporates AI-powered recruitment capabilities and IoT-based attendance tracking to enhance operational efficiency and reduce manual work.

Developed as a collaborative graduation project, Staffly brings together modern web technologies, backend services, artificial intelligence, and hardware integration in one unified system.

---

## Key Features

### 1. Employee Management
- Centralized employee records and profile management.
- Employee information organization and administration.
- Role-based access for different user types.

### 2. Attendance Management
- Real-time attendance tracking.
- IoT-based attendance integration using RFID technology.
- Attendance records, late arrivals, and absence tracking.
- Leave and permission management.

### 3. Payroll Management
- Automated payroll calculations.
- Salary and payroll data management.
- Integration with employee attendance records.

### 4. Project Management
- Project organization and management.
- Task and team coordination.
- Employee project assignments.

### 5. Recruitment Management (ATS)
- Applicant tracking and recruitment workflows.
- CV parsing and candidate evaluation.
- AI-assisted candidate ranking.

### 6. Notifications
- Real-time notifications.
- Updates for important system activities.

---

## Technology Stack

| Category                | Technologies                           |
| ----------------------- | -------------------------------------- |
| Frontend                | React.js, Vite, JavaScript |
| UI & Styling            | Tailwind CSS              |
| State Management        | Redux, Redux ToolKit                |
| Form Management         | Formik & Yup                                |
| API Integration         | Axios, REST APIs                       |
| Real-Time Communication | Socket.IO                              |
| Backend                 | Node.js, Express.js                    |
| Database                | MongoDB, Mongoose                      |
| AI & Machine Learning   | Python, ONNX                           |
| Hardware & IoT          | ESP32, RFID, C++                       |
| Version Control         | Git, GitHub                            |

---

## Project Architecture

Staffly follows a modular architecture that separates the main application components into dedicated services:

```text
Staffly/
│
├── backend/       # Backend APIs and business logic
├── frontend/      # React-based web application
├── ml_workspace/  # AI and machine learning components
│
├── .gitignore
├── README.md
└── package-lock.json
```

---

## User Roles

The system supports different user roles with dedicated permissions and responsibilities:

- **Manager:** Oversees organizational activities and project operations.
- **HR:** Manages employee records, attendance, payroll, and recruitment.
- **Employee:** Accesses personal information and relevant HR services.

---

## My Contribution

**Role: Frontend Developer**

Contributed to the frontend development of Staffly, focusing on building responsive and maintainable user interfaces and integrating frontend functionality with backend services.

Key areas of contribution include:

- Developing reusable React components.
- Building responsive user interfaces.
- Managing application state using Redux Toolkit.
- Managing asynchronous server data using TanStack Query.
- Handling forms and form validation using Formik.
- Integrating REST APIs using Axios.
- Implementing interactive dashboard functionality.

---

## Getting Started

### Prerequisites

Make sure you have the following installed:

- Node.js
- npm
- MongoDB

### Installation

**1. Clone the repository**

```bash
git clone https://github.com/alaa-ahmed38/Graduation-Project-Staffly-HRMS-.git
```

**2. Navigate to the project directory**

```bash
cd Graduation-Project-Staffly-HRMS-
```

**3. Install dependencies**

Follow the installation instructions in the respective backend and frontend directories.

**4. Configure environment variables**

Create the required `.env` files based on the environment variables expected by each service.

**5. Run the application**

Start the backend and frontend services separately using their respective development scripts.

---

## Project Information

- **Project Name:** Staffly – Smart HRMS
- **Project Type:** Graduation Project
- **Development Approach:** Collaborative Team Development
- **Repository:** [Graduation-Project-Staffly-HRMS-](https://github.com/alaa-ahmed38/Graduation-Project-Staffly-HRMS-)

---

## Acknowledgements

Developed as a collaborative graduation project through teamwork, knowledge sharing, and the integration of multiple software development disciplines.

Special appreciation to all team members who contributed to building and delivering this project.