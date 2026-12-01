# 💰 Python Financial Monitor — Docker, CI & AWS ECR Public

![Python](https://img.shields.io/badge/Python-3.13-blue)
![Docker](https://img.shields.io/badge/Docker-Containerized-2496ED)
![AWS](https://img.shields.io/badge/AWS-ECR%20Public-FF9900)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-CI-2088FF)

## 📌 Project Overview

**Python Financial Monitor** is a lightweight, containerized Python application designed to calculate financial balances and generate simple financial alerts based on income and expenses.

The project demonstrates practical skills in Python development, modular programming, automated testing, Docker containerization, Git version control, GitHub Actions, and AWS container image distribution.

It was developed as a hands-on Cloud Engineering and DevOps learning project.

### Key Features

- Calculate financial balances from income and expenses.
- Display alerts for positive, negative, or zero balances.
- Configure financial values using environment variables.
- Run the application locally or inside a Docker container.
- Validate calculation logic with automated unit tests.
- Automatically run tests and build a Docker image using GitHub Actions.
- Distribute the container image through Amazon ECR Public.

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Python 3.13 | Application development |
| Python unittest | Automated unit testing |
| Docker | Application containerization |
| Ubuntu / WSL2 | Linux development environment |
| Git & GitHub | Version control and source code hosting |
| GitHub Actions | Continuous Integration (CI) |
| AWS CLI | Command-line access to AWS services |
| Amazon ECR Public | Public Docker image registry |

## 🏗️ Architecture

```text
                    Developer
                        |
                        v
                 Git Repository
                        |
                        v
                     GitHub
                        |
                        v
                 GitHub Actions
                        |
             +----------+----------+
             |                     |
             v                     v
       Python Unit Tests      Docker Image Build
             |                     |
             +----------+----------+
                        |
                 CI Validation

-------------------------------------------------

                 Local Developer
                        |
                        v
                Docker Image Build
                        |
                        v
                  Docker Push
                        |
                        v
                 AWS ECR Public
                        |
                        v
                  Docker Pull
                        |
                        v
                Local Container Run
```

**Note:** GitHub Actions currently runs automated tests and builds a Docker image. Publishing to Amazon ECR Public is performed manually using Docker and the AWS CLI. Automatic cloud deployment is not implemented.

## 📁 Project Structure

```text
financeiro-python/
├── .github/
│   └── workflows/
│       └── testes.yml
├── app.py
├── financeiro.py
├── test_financeiro.py
├── Dockerfile
├── .dockerignore
├── .gitignore
└── README.md
```

### Main Components

- `app.py` — Application entry point, financial inputs, and alerts.
- `financeiro.py` — Reusable financial balance calculation function.
- `test_financeiro.py` — Automated unit tests for balance calculations.
- `Dockerfile` — Instructions for building the application image.
- `.dockerignore` — Excludes unnecessary files from the Docker build context.
- `.github/workflows/testes.yml` — GitHub Actions CI workflow.

## ⚙️ Environment Variables

| Variable | Description | Default |
|---|---|---|
| `RECEITA` | Total income | `5000` |
| `DESPESAS` | Total expenses | `3200` |

The application uses default values when these variables are not provided.

## 🚀 Getting Started

### Prerequisites

- Python 3.13 or compatible Python 3 version
- Docker
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/Gondran85/financeiro-python-docker.git

cd financeiro-python-docker
```

### 2. Run the Application with Python

```bash
python3 app.py
```

### 3. Build the Docker Image

```bash
docker build -t financeiro-python:local .
```

### 4. Run with Default Values

```bash
docker run --rm financeiro-python:local
```

### 5. Run with Custom Values

```bash
docker run --rm \
  -e RECEITA=10000 \
  -e DESPESAS=6000 \
  financeiro-python:local
```

### 6. Run Using an Environment File

Create a `.env` file:

```dotenv
RECEITA=15000
DESPESAS=8500
```

Run the container:

```bash
docker run --rm \
  --env-file .env \
  financeiro-python:local
```

Do not commit `.env` files containing private information.

## 📊 Example Output

With the default values:

```text
=== ALERTA FINANCEIRO ===

Receita: R$ 5000.00
Despesas: R$ 3200.00

Saldo positivo!
Saldo atual: R$ 1800.00
Continue mantendo suas finanças equilibradas.
```

The output demonstrates the positive balance scenario. The application also supports zero and negative balance scenarios.

## 🧪 Automated Unit Tests

The project includes three unit tests using Python's built-in `unittest` framework.

| Test | Scenario | Expected Result |
|---|---|---|
| `test_saldo_positivo` | 5000 - 3200 | 1800 |
| `test_saldo_negativo` | 3000 - 3200 | -200 |
| `test_saldo_zerado` | 3200 - 3200 | 0 |

Run tests locally:

```bash
python3 -m unittest -v test_financeiro
```

Expected test summary:

```text
Ran 3 tests

OK
```

## 🔄 Continuous Integration with GitHub Actions

The repository includes a GitHub Actions CI workflow that runs whenever changes are pushed to the `main` branch.

### Pipeline Steps

1. Check out the repository.
2. Set up Python 3.13.
3. Run automated unit tests.
4. Build the Docker image if previous steps succeed.

Docker build command used by CI:

```bash
docker build -t financeiro-python:ci .
```

**Verified result:** Three unit tests passed, and the Docker image build completed successfully on a GitHub-hosted Ubuntu runner.

[View GitHub Actions](https://github.com/Gondran85/financeiro-python-docker/actions)

## ☁️ Amazon ECR Public Integration

The application image has been manually published to **Amazon Elastic Container Registry (ECR) Public**.

### Public Image

```text
public.ecr.aws/v4s4m8d6/financeiro-python:v1
```

[View the image repository on Amazon ECR Public](https://gallery.ecr.aws/v4s4m8d6/financeiro-python)

### Pull the Image

```bash
docker pull public.ecr.aws/v4s4m8d6/financeiro-python:v1
```

### Run the Published Image

```bash
docker run --rm \
  public.ecr.aws/v4s4m8d6/financeiro-python:v1
```

### Run with Custom Environment Variables

```bash
docker run --rm \
  -e RECEITA=8000 \
  -e DESPESAS=4500 \
  public.ecr.aws/v4s4m8d6/financeiro-python:v1
```

The image was published and verified using the AWS CLI and Docker. Its `v1` tag was confirmed in Amazon ECR Public, and the application was successfully executed using its public image reference.

**Important:** Amazon ECR Public stores and distributes the image. The application currently runs locally in Docker, not on AWS ECS, AWS EC2, or another cloud compute service.

## 🔐 Security Practices

The project applies introductory security practices:

- Exclude local `.env` files from Git.
- Use `.dockerignore` to reduce unnecessary Docker build content.
- Avoid hardcoding cloud credentials or secrets in source files.
- Verify container contents before public distribution.
- Use temporary AWS CLI login credentials instead of permanent IAM access keys for manual operations.
- Use a temporary Docker configuration for manual ECR authentication.
- Avoid provisioning unnecessary paid cloud resources.

These practices reduce common risks but do not replace comprehensive container vulnerability scanning, dependency auditing, or production security reviews.

## 📚 Skills Demonstrated

- Python programming and reusable functions
- Financial calculation logic and conditional statements
- Automated unit testing
- Docker image creation and container execution
- Linux command-line operations
- Git branching and commits
- GitHub Actions CI workflows
- AWS CLI authentication and resource inspection
- Public container image distribution with Amazon ECR
- Introductory cloud security and cost awareness

## 🗺️ Future Improvements

- [ ] Validate financial input values and handle invalid input
- [ ] Improve unit test coverage
- [ ] Add structured logging
- [ ] Introduce persistent financial records
- [ ] Add container image vulnerability scanning
- [ ] Automate image publishing to Amazon ECR using GitHub Actions and secure AWS authentication
- [ ] Add versioned Docker release tags
- [ ] Expand cloud monitoring and observability

## 👨‍💻 Author

**Gondran85**

Software Engineering | Cloud Engineering & DevOps Learning Portfolio

[GitHub Profile](https://github.com/Gondran85)

## 📄 License

No license has been specified for this project yet. See the repository for its current usage terms.