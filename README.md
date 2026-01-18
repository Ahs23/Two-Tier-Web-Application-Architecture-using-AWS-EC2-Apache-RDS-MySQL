🚀 Two-Tier Web Application Architecture using AWS EC2, Apache & RDS MySQL
📌 Description

This project demonstrates a two-tier architecture on AWS, where a MySQL database hosted on Amazon RDS is securely accessed from an Apache web server running on an EC2 instance. The EC2 instance connects to the RDS MySQL database via SSH (PuTTY), allowing execution of SQL operations such as INSERT, UPDATE, SELECT, and FILTER queries.

The project validates secure connectivity, network isolation using Security Groups, and real-time database interaction from an application server, closely simulating a production-grade cloud environment.

🧩 Architecture Overview

Tier 1 – Application Layer

Amazon EC2 instance

Apache Web Server installed

Accessed via SSH using PuTTY

MySQL client installed for database interaction

Tier 2 – Database Layer

Amazon RDS (MySQL Engine)

Private database instance

Accessible only from EC2 via Security Group rules

🛠️ AWS Services Used

Amazon EC2 – Compute instance hosting Apache

Amazon RDS (MySQL) – Managed relational database

Amazon VPC – Network isolation

Security Groups – Controlled inbound access

PuTTY – SSH connectivity from local machine

🔐 Security Configuration

EC2 Security Group:

SSH (Port 22) – Allowed from trusted IP

RDS Security Group:

MySQL/Aurora (Port 3306) – Allowed only from EC2 Security Group

No public access to RDS database

This ensures least privilege access and secure inter-service communication.

🗄️ Database Operations Performed

The following SQL operations were successfully executed from the EC2 instance:

View available databases

Insert records into MySQL table

Update existing records

Filter data using conditional queries

Retrieve complete dataset

Sample Queries Executed:
INSERT INTO aws_batch VALUES ('1','Arman','Pune','90');
UPDATE aws_batch SET city='Pune' WHERE name='Rohan';
SELECT * FROM aws_batch;
SELECT * FROM aws_batch WHERE city='Pune' AND marks=90;

📷 Project Screenshots

Connected RDS database to EC2 instance

Accessing MySQL via EC2 using PuTTY

Installing MySQL client on EC2

Running SQL queries on RDS MySQL

Security Group rules allowing port 3306 access

(Images included in repository for reference)

📖 Extended Description

This project was designed to simulate a real-world cloud deployment scenario, where application servers and databases are separated into independent tiers for scalability, security, and performance.

The EC2 instance acts as the application layer, hosting Apache and serving as a secure gateway to the database. The Amazon RDS MySQL instance represents the data layer, offering automated backups, high availability, and managed database operations without administrative overhead.

By connecting to the RDS instance from EC2 using the MySQL client, this project validates:

Proper VPC networking

Secure Security Group-based access

Real-time database interaction from compute resources

Best practices for two-tier AWS architectures

This setup mirrors how modern cloud-based web applications are deployed in production environments and showcases hands-on experience with core AWS services.

🎯 Key Learnings

EC2 ↔ RDS secure connectivity

MySQL database management on AWS

Security Group configuration best practices

Two-tier architecture design

Real-world troubleshooting and validation

📌 Future Enhancements

Connect Apache web app to MySQL backend

Enable Multi-AZ deployment for RDS

Add IAM role-based access

Implement automated backups & monitoring

Convert to Three-Tier Architecture (ALB + EC2 + RDS)

👤 Author

Arman Shaikh
AWS Cloud Enthusiast | Data Analyst | Aspiring Cloud Architect
