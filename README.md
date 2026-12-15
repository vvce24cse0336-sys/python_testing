# Automated CI/CD Pipeline Using Jenkins, GitHub, Python Flask, Pytest, and Docker

A beginner-friendly DevOps project that demonstrates how Jenkins can automate Python dependency installation, application testing, and Docker image creation.

## Project Overview

This project contains a simple Flask web application and a Jenkins pipeline. Jenkins retrieves the source code from GitHub, checks the Python and Docker environment, sets up a Python virtual environment, installs the required packages, runs Ruff lint checks, executes Pytest with coverage, audits dependencies with `pip-audit`, builds and deploys the Docker container, and runs a Trivy vulnerability scan.

> **macOS Port Note:** On this MacBook, macOS Control Center (AirPlay Receiver) listens on port `5000`, so local/container host commands map the app to port `5001` (`http://localhost:5001/`).

## Technologies Used

- **Python** — application language
- **Flask** — lightweight web framework
- **Pytest** — automated testing
- **Jenkins** — CI pipeline automation
- **GitHub** — source-code hosting and version control
- **Docker** — application containerization

## Project Structure

```text
jenkins-devops-project/
├── app.py
├── requirements.txt
├── test_app.py
├── Dockerfile
├── Jenkinsfile
└── .dockerignore
```

| File | Purpose |
|---|---|
| `app.py` | Flask application with a home page and health-check endpoint |
| `requirements.txt` | Python dependencies required by the project |
| `test_app.py` | Automated tests for the home page and health endpoint |
| `Dockerfile` | Instructions for building the Docker image |
| `Jenkinsfile` | Defines the Jenkins pipeline stages |
| `.dockerignore` | Excludes unnecessary files from the Docker build context |

## Application Endpoints

When the application is running on host port `5001`:

- Home page: `http://localhost:5001/`
- Health check: `http://localhost:5001/health`
- Readiness check: `http://localhost:5001/ready`
- Version info: `http://localhost:5001/version`

The health-check endpoint returns:

```json
{
  "status": "healthy"
}
```

## Prerequisites

Install and configure the following tools on macOS:

- Python 3 (`/opt/homebrew/bin/python3`)
- Git
- Jenkins (`/opt/homebrew/bin/jenkins-lts`)
- Docker Desktop (`/Applications/Docker.app/Contents/Resources/bin/docker`)
- Trivy (`brew install trivy`)

Make sure Docker Desktop is running before executing Docker commands. The Jenkins pipeline sets `PATH` and executable locations for this MacBook and uses a local `.venv` virtual environment to comply with Homebrew Python's externally-managed environment rules.

## Run Locally

Open Terminal (`zsh`) in the project directory.

### 1. Create a virtual environment and install dependencies

```zsh
/opt/homebrew/bin/python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

### 2. Run code quality checks, tests, and dependency audit

```zsh
python -m ruff check app.py test_app.py
python -m pytest --cov=app --cov-report=term-missing -v
python -m pip_audit -r requirements.txt
```

The included test suite checks that:
- The home page responds with HTTP 200 and contains the expected welcome message.
- The `/health` endpoint responds with HTTP 200 and reports `healthy`.
- The `/ready` endpoint responds with HTTP 200 and reports `ready`.
- The `/version` endpoint responds with HTTP 200 and reports the application name and version.

Expected result: **4 tests passed**.

### 3. Start the Flask application directly (optional)

```zsh
python app.py
```

Open `http://localhost:5001/` in your browser (defaults to port `5001` on macOS; set `PORT` to override). Stop the local server with `Ctrl+C`.

## Build and Run with Docker

Run these commands from the project directory (if `docker` is not on your `PATH`, use `/Applications/Docker.app/Contents/Resources/bin/docker`).

### 1. Build the image

```zsh
/Applications/Docker.app/Contents/Resources/bin/docker build -t jenkins-devops-app .
```

### 2. Start a container

```zsh
/Applications/Docker.app/Contents/Resources/bin/docker run -d --name jenkins-devops-app -p 5001:5000 jenkins-devops-app
```

Open the home page at `http://localhost:5001/` and the health check at `http://localhost:5001/health`.

### 3. Scan the image with Trivy (optional)

```zsh
trivy image --scanners vuln --severity HIGH,CRITICAL --exit-code 0 --no-progress jenkins-devops-app
```

### Useful Docker commands

```zsh
# List images
/Applications/Docker.app/Contents/Resources/bin/docker images

# List running containers
/Applications/Docker.app/Contents/Resources/bin/docker ps

# List all containers, including stopped containers
/Applications/Docker.app/Contents/Resources/bin/docker ps -a

# View application logs
/Applications/Docker.app/Contents/Resources/bin/docker logs jenkins-devops-app

# Stop the container
/Applications/Docker.app/Contents/Resources/bin/docker stop jenkins-devops-app

# Start the existing container again
/Applications/Docker.app/Contents/Resources/bin/docker start jenkins-devops-app
```

If Docker reports that the container name is already in use, the container already exists. Check it with `docker ps -a`, then run `docker start jenkins-devops-app` if it is stopped. To recreate it using the latest image, remove the old container first:

```zsh
/Applications/Docker.app/Contents/Resources/bin/docker rm -f jenkins-devops-app
/Applications/Docker.app/Contents/Resources/bin/docker run -d --name jenkins-devops-app -p 5001:5000 jenkins-devops-app
```

**Note:** Removing a container does not remove the Docker image, but it does remove that container instance.

## Jenkins Pipeline Setup

1. Open your Jenkins dashboard.
2. Create a **Pipeline** job (or open your existing pipeline job).
3. Configure the job to retrieve its `Jenkinsfile` from source control.
4. Set the repository URL to your GitHub repository.
5. Set the branch to `*/main` and the Script Path to `Jenkinsfile`.
6. Save the job and click **Build Now**.
7. Open the latest build and select **Console Output** to review the logs.

The pipeline used in this project includes these stages:

1. **Checkout** — Jenkins obtains the source code from GitHub through the job's SCM configuration. The named stage in the current Jenkinsfile prints a message because Jenkins performs the actual checkout automatically.
2. **Check Python and Docker** — verifies `/opt/homebrew/bin/python3`, `pip`, and `/Applications/Docker.app/Contents/Resources/bin/docker`.
3. **Install Dependencies** — creates `.venv` if needed and installs packages from `requirements.txt`.
4. **Code Quality Check** — runs `ruff check app.py test_app.py`.
5. **Run Tests with Coverage** — executes `pytest` with XML coverage and JUnit reporting.
6. **Dependency Security Audit** — runs `pip_audit -r requirements.txt`.
7. **Build Docker Image** — builds the image tagged `jenkins-devops-app`.
8. **Deploy Docker Container** — replaces any existing container and runs `jenkins-devops-app` on host port `5001` mapped to container port `5000`.
9. **Trivy Security Scan** — scans `jenkins-devops-app` for `HIGH` and `CRITICAL` vulnerabilities with Trivy.
10. **Pipeline Complete** — reports successful completion.

If a required stage fails, the pipeline normally stops before later stages run.

### Important configuration note

The Jenkinsfile may contain machine-specific paths to Python and Docker executables. If you use another computer or Jenkins agent, update those paths or configure Python and Docker in a portable way for that environment. Ensure Docker is available to the Jenkins service account.

## Workflow

```text
Developer updates code
        |
        v
       GitHub
        |
        v
      Jenkins
        |
        v
Check Python and install dependencies
        |
        v
 Run automated tests with Pytest
        |
        v
 Build Docker image (if prior stages pass)
        |
        v
Start container manually
        |
        v
Verify the Flask application and health endpoint
```

## What This Project Demonstrates

- CI pipeline automation with Jenkins
- Source-code management using GitHub
- Automated Python testing using Pytest
- Packaging a Flask application into a Docker image
- Running and verifying a containerized web application

## Possible Future Improvements

- Configure a GitHub webhook to trigger builds on new commits.
- Add an automated deployment stage.
- Pin dependency versions for more reproducible builds.
- Use a consistent Python version for testing and the Docker image.
- Add more application tests and a pipeline health-check stage.
- Store credentials securely in Jenkins Credentials rather than in source code.

## Author

**Akhil P**

GitHub: [loopwithakhil](https://github.com/loopwithakhil)

## License

Add a license file if you intend to distribute or reuse this project publicly.
