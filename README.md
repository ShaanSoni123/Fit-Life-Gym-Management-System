🏋️ FitLife Gym Management System

A full-stack Java web application for managing gym member records with secure authentication and real-time database integration. Built with JSP, JDBC, and IBM i (AS/400) to demonstrate enterprise-level web development and legacy system integration.
🔧 Technologies Used
Backend
- Java (JSP & Servlets)
- JDBC for database connectivity
- Session management for authentication
Database
- IBM i (AS/400)
- JT400 JDBC driver
Server
- Apache Tomcat 9.x
Frontend
- HTML5 & CSS3
- Responsive design patterns
Development Tools
- NetBeans IDE
- Git for version control
✨ Features
- 🔐 Secure Authentication — Session-based login with validation and timeout protection
- 👥 Member Management — View and search gym member records in real time
- 💾 Database Integration — Direct connection to IBM i (AS/400) using JDBC
- ♻️ Reusable Components — Modular JSP includes for navigation, headers, and footers
- 🛡️ Security Features — SQL injection prevention with prepared statements
- ⚡ Dynamic Content — Real-time data rendering without page refreshes
- 🎨 Clean UI — Intuitive interface designed for ease of use
🚀 How to Run
Prerequisites
- JDK 8 or higher
- Apache Tomcat 9.x
- NetBeans IDE (or any Java IDE)
- IBM i JDBC driver (jt400.jar)
- Access to an IBM i database
Installation Steps
1. Clone the repository
git clone https://github.com/YP2032006/fit-life-gym-management.git
cd fit-life-gym-management
2. Open in NetBeans
- Go to File → Open Project.
- Select the cloned directory.
3. Add JDBC Driver
- Right-click the project → Properties → Libraries.
- Choose Add JAR/Folder and select jt400.jar.
4. Configure Apache Tomcat
- Go to Tools → Servers → Add Server.
- Select Apache Tomcat and specify the installation path.
- Set the HTTP port (default 8080).
5. Update Database Configuration
Modify the connection settings in your servlet or configuration file.

Important — Do not commit database credentials to Git.
6. Deploy and Run
- Right-click the project → Clean and Build.
- Right-click the project → Run.
- Open http://localhost:8080/FitLife.
Default Login (for testing)
- Username — admin
- Password — admin
⚠️ Change these credentials before production use!
🔒 Security Features
- Session Management — Automatic timeout after 30 minutes of inactivity
- SQL Injection Prevention — All queries use prepared statements
- Input Validation — Server-side validation on all form inputs
- Access Control — Login required for all member-facing pages
- Credential Protection — Database passwords excluded from the repository
💡 What We Learned
Building FitLife taught us how to work with several parts of an enterprise Java application.
- Enterprise Java Development — Structuring web applications with JSP and Servlets
- Database Connectivity — Managing JDBC connections, prepared statements, and result sets
- Session Management — Implementing authentication flows with session tracking
- Legacy Systems — Working with IBM i (AS/400) in an enterprise environment
- MVC Architecture — Separating application logic from presentation
- Deployment — Configuring and deploying applications to Apache Tomcat
- Security Best Practices — Preventing SQL injection and managing user sessions safely
Our biggest challenges were understanding the IBM i database structure and keeping each user's session data separate.
🔮 Future Enhancements
- Add member registration and profile editing
- Implement membership expiration tracking and alerts
- Generate PDF reports for member data
- Add advanced search filters for membership type and status
- Create a dashboard with analytics and charts
- Add email notifications for membership renewals
- Implement role-based access control for administrators and staff
📌 Notes
- Database credentials are excluded from this repository.
- We built this project for educational purposes to demonstrate full-stack development skills.
- FitLife uses MVC architecture to separate application responsibilities.
- Compatible with Java 8+ and Tomcat 9.x.
- Designed with scalability and maintainability in mind.
🤝 Contributing
This is an academic project, but suggestions are welcome!
1. Fork the repository.
2. Create a feature branch (git checkout -b feature/AmazingFeature).
3. Commit your changes (git commit -m 'Add some AmazingFeature').
4. Push to the branch (git push origin feature/AmazingFeature).
5. Open a pull request.
📝 License
This project is open source and available under the MIT License.
👤 Authors
Shaan Soni — Student Software Developer
Yash Patel — Student Software Developer

We built FitLife to explore how a Java web application can connect to an existing IBM i database while giving gym staff a simple way to find member records.

Yash Patel’s links

🌐 GitHub · 💼 LinkedIn · 📧 Email
🤝 Contributors
- Shaan Soni — Implemented the 30-minute inactivity timeout, updated the login page markup, and refined the navigation typography.
- Yash Patel — Built the original FitLife application for searching and viewing gym member records.
🙏 Acknowledgments
- We built FitLife as our final academic project to demonstrate enterprise Java web development.
- Thanks to our instructors for their guidance on JDBC and session management.
- Real-world gym management systems inspired the project.
⭐ If you found this project helpful, please consider giving it a star!

💼 For Recruiters — FitLife demonstrates our experience with Java web development, database integration, session security, and enterprise systems.
