# code-builder-demo — MuleSoft Calculator API

A **MuleSoft Mule 4** REST API built and scaffolded using **Anypoint Code Builder**, demonstrating a simple calculator service designed with API-led connectivity principles.

---

## 📌 Overview

`code-builder-demo` is a Mule 4 integration application that exposes a RESTful Calculator API. It is designed using a **RAML 1.0** API specification and implemented with **APIKit**, automatically generating routing flows from the spec. The application is deployed to **CloudHub 2.0**.

---

## 🛠️ Technology Stack

| Component              | Version / Details                          |
|------------------------|--------------------------------------------|
| **Mule Runtime**       | 4.11.6 (min: 4.11.0)                       |
| **Java**               | Java 17                                    |
| **APIKit Module**      | 1.12.6                                     |
| **HTTP Connector**     | 1.12.1                                     |
| **API Spec Language**  | RAML 1.0                                   |
| **Build Tool**         | Maven (mule-maven-plugin 4.10.0)           |
| **IDE**                | Anypoint Code Builder (VS Code extension)  |
| **Deployment Target**  | CloudHub 2.0 (US East 2)                   |

---

## 📁 Project Structure

```
code-builder-demo/
├── code-builder-demo.raml          # RAML 1.0 API Specification
├── code-builder-demo.yaml          # OAS/YAML representation of the API spec
├── exchange.json                   # Anypoint Exchange metadata
├── mule-artifact.json              # Mule application artifact descriptor
├── pom.xml                         # Maven project descriptor & dependencies
├── src/
│   ├── main/
│   │   ├── mule/
│   │   │   └── code-builder-demo.xml   # Mule flows (APIKit-generated)
│   │   └── resources/
│   │       └── log4j2.xml              # Logging configuration
│   └── test/
│       └── resources/
│           └── log4j2-test.xml         # Test logging configuration
└── .gitignore
```

---

## 🔌 API Specification

The API is defined in [`code-builder-demo.raml`](./code-builder-demo.raml) using **RAML 1.0**.

The Calculator API exposes arithmetic operations over HTTP. Example operations include:

- **Addition** – Adds two numbers
- **Subtraction** – Subtracts one number from another
- **Multiplication** – Multiplies two numbers
- **Division** – Divides one number by another

---

## 🚀 Deployment

### CloudHub 2.0 (Live)

The application is deployed to **CloudHub 2.0** with the following configuration:

| Property               | Value                                   |
|------------------------|-----------------------------------------|
| **Application Name**   | `code-builder-demo`                     |
| **Environment**        | Sandbox                                 |
| **Target**             | CloudHub US East 2                      |
| **Mule Runtime**       | 4.12.2 (Java 17)                        |
| **vCores**             | 0.1                                     |
| **Replicas**           | 1                                       |
| **Public URL**         | `https://code-builder-demo-a47wio.5sc6y6-4.usa-e2.cloudhub.io` |

### Run Locally

**Prerequisites:**
- Java 17
- Maven 3.8+
- Anypoint Code Builder or Anypoint Studio

**Steps:**

```bash
# Clone the repository
git clone https://github.com/pravinraj811-coder/mule-code-builder-calc-demo.git
cd mule-code-builder-calc-demo

# Build the project
mvn clean package -DskipTests

# Run locally (via Anypoint Code Builder)
# Use the Run Configuration in VS Code or Anypoint Studio
```

---

## ⚙️ Configuration

Environment-specific properties should be set in `src/main/resources/`. Use **Anypoint Runtime Manager** to configure secure properties and environment variables for CloudHub deployments.

> Never hardcode credentials. Use Anypoint Secrets Manager or property placeholders.

---

## 🧪 Testing

MUnit tests can be run using Maven:

```bash
mvn test
```

Test resources are located in `src/test/resources/`.

---

## 📦 Dependencies

| GroupId                    | ArtifactId              | Version  | Type        |
|----------------------------|-------------------------|----------|-------------|
| `org.mule.modules`         | `mule-apikit-module`    | 1.12.6   | mule-plugin |
| `org.mule.connectors`      | `mule-http-connector`   | 1.12.1   | mule-plugin |
| `eea53da0-c5d6-4e9b-a93e-ff6ba2e79720` | `code-builder-demo` | 1.0.0 | RAML spec (zip) |

---

## 🔗 References

- [MuleSoft Documentation](https://docs.mulesoft.com/general/)
- [Anypoint Code Builder Docs](https://docs.mulesoft.com/anypoint-code-builder/latest/)
- [CloudHub 2.0 Deployment Guide](https://docs.mulesoft.com/cloudhub-2/ch2-deploy-private-space)
- [APIKit Overview](https://docs.mulesoft.com/apikit/latest/)
- [RAML 1.0 Specification](https://github.com/raml-org/raml-spec/blob/master/versions/raml-10/raml-10.md/)

---

## 👤 Author

**Pravin Raj**  
GitHub: [@pravinraj811-coder](https://github.com/pravinraj811-coder)

---

*Built with ❤️ using [Anypoint Code Builder](https://www.mulesoft.com/platform/anypoint-code-builder)*