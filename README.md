Job Portal - Spring Boot Edition

A backend application designed to add, update, and delete jobs,get jobs with clean REST APIs.
Built using Java, Spring Boot, and PostgreSQL, this project demonstrates full CRUD operations for managing job postings.

📌 Key Highlights

Layered architecture: Controller → Service → Repository

REST endpoints for job fetching, creation, updating, and deletion

Tested with Postman for robust API functionality

Added Lombok for cleaner entity and DTO classes (no boilerplate getters/setters)

🚀 Features

* Add a new job

* Update an existing job

* Delete a job

* View all jobs

🛠️ Tech Stack

* Java 17

* Spring Boot

* Spring Data JPA (Hibernate)

* PostgreSQL

* Maven

* Lombok

⚡ How to Run
1. Clone the Repository
git clone https://github.com/your-username/job-portal-springboot.git
cd job-portal-springboot

2. Configure Database

Update src/main/resources/application.properties with your PostgreSQL (pgAdmin4) credentials:

spring.datasource.url=jdbc:postgresql://localhost:5432/job_portal
spring.datasource.username=your_username
spring.datasource.password=your_password
spring.jpa.hibernate.ddl-auto=update

3. Build & Run

Using Maven (command line):

mvn spring-boot:run


Using IntelliJ IDEA / Eclipse: Run the main class annotated with @SpringBootApplication.


📡 Example APIs

Load Initial Data

Endpoint: GET /load

Description: Loads sample jobs data into the database.

Response: "Success"

Get All Jobs

Endpoint: GET /jobPosts

Description: Returns all job postings.

Get Job by ID

Endpoint: GET /jobPost/{id}

Description: Fetch a specific job by its unique ID.

Add a New Job

Endpoint: POST /jobPost

Description: Adds a new job to the database.

Body: JSON containing job details.

Delete a Job

Endpoint: DELETE /jobPost/{id}

Description: Deletes the job with the specified ID.

Search Jobs by Keyword

Endpoint: GET /jobPosts/keyword/{keyword}

Description: Returns all jobs that match the given keyword.

Update a Job

Endpoint: PUT /jobPost

Description: Updates an existing job with the provided JSON data.

🔮 Future Enrichments

Frontend Integration: Add a modern UI using React or Angular for a user-friendly experience.

Authentication & Security: Implement Spring Security with JWT/OAuth2 for role-based access (Admin/Recruiter/Applicant).

Microservices Architecture: Refactor into microservices for scalability.
