# 📡 Telstra Integration Project — Telecom Domain

> RESTful API integration between Telstra telecom systems and contractor platforms, built at Infosys.

---

## 📌 Project Overview

This project involved building and maintaining backend integration services between **Telstra's** internal telecom systems and external contractor platforms. The goal was to enable seamless, real-time data exchange between systems while improving performance and reliability of legacy backend modules.

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Language | Java (Core Java, J2EE) |
| Framework | Spring Boot, Spring MVC |
| Architecture | REST APIs |
| ORM | Hibernate, JPA |
| Database | MySQL, SQL Server |
| Testing | JUnit, Mockito |
| Tools | Git, Maven, Postman, IntelliJ IDEA |
| Methodology | Agile / Scrum |

---

## 🎯 Problem It Solves

Telstra's legacy backend modules were tightly coupled, slow, and hard to maintain. Contractor platforms had no clean API layer to communicate with Telstra's internal systems. This project built a reliable REST API integration layer and refactored legacy code — making the system faster, maintainable, and scalable.

---

## 👩‍💻 My Role & Contributions

- Developed **RESTful APIs** using Java and Spring Framework enabling seamless integration between Telstra systems and contractor platforms
- **Refactored legacy backend modules** — improved application runtime efficiency by **40%**
- Designed and executed **JUnit & Mockito test cases** to ensure code reliability and stable deployments
- Participated in debugging and resolving backend issues supporting **continuous delivery**
- Worked in **Agile Scrum** environment delivering backend features within sprint timelines
- Performed **code reviews** ensuring adherence to coding standards and best practices

---

## 🔑 Key Highlights

- ✅ 40% improvement in application performance through code refactoring
- ✅ Clean REST API layer enabling contractor platform integration
- ✅ Comprehensive JUnit & Mockito test coverage
- ✅ Legacy module modernization with zero downtime
- ✅ Continuous delivery in Agile sprint cycles

---

## 📂 Project Structure

```
telstra-integration/
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   ├── controller/       # REST API controllers
│   │   │   ├── service/          # Business logic layer
│   │   │   ├── repository/       # Database access layer
│   │   │   ├── model/            # Entity & DTO classes
│   │   │   ├── integration/      # Telstra system connectors
│   │   │   └── config/           # Application configuration
│   │   └── resources/
│   │       └── application.properties
│   └── test/                     # JUnit & Mockito test cases
├── pom.xml                        # Maven build file
└── README.md
```

---

## ⚙️ How to Run

```bash
# 1. Clone the repository
git clone https://github.com/yourusername/telstra-integration.git

# 2. Navigate to project directory
cd telstra-integration

# 3. Build with Maven
mvn clean install

# 4. Run the application
mvn spring-boot:run

# 5. Test APIs via Postman
Import the Postman collection from /postman directory
```

---

## 🌐 API Endpoints (Sample)

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/v1/contractor/list` | Fetch all contractors |
| POST | `/api/v1/contractor/assign` | Assign contractor to task |
| GET | `/api/v1/telstra/status/{id}` | Get integration status |
| PUT | `/api/v1/telstra/update` | Update integration data |

---

## 📈 Performance Improvement

```
Before Refactoring:   ████████████████████  ~2400ms avg response
After Refactoring:    ████████████          ~1440ms avg response
                                             40% faster ✅
```

---

## 👩‍🔧 Author

**Maneesha Gangireddi**
Java Backend Developer | 5+ Years Experience
📧 gangireddimaneesha@gmail.com
🔗 [LinkedIn](https://linkedin.com/in/maneesha-gangireddi-93a272187)
