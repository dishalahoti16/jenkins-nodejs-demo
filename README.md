# Jenkins CI/CD Pipeline for Node.js & Docker

An automated end-to-end CI/CD pipeline built with **Jenkins**, **Docker**, **Docker Hub**, and **GitHub Webhooks** on an **AWS EC2 Ubuntu** server. Every code push to the `main` branch automatically triggers Jenkins to build, test, push, and redeploy the containerized Node.js application.

---

## CI/CD Architecture Diagram

```mermaid
flowchart LR
    A[Developer Push<br/>GitHub: main] -->|GitHub Webhook<br/>/github-webhook/| B[Jenkins Server<br/>EC2 Port 8080]
    B --> C[1. Checkout<br/>Clone Repo]
    C --> D[2. Build<br/>docker build]
    D --> E[3. Test<br/>node -v check]
    E --> F[4. Push<br/>Docker Hub Registry]
    F --> G[5. Deploy<br/>Run Container on Port 3000]
    F -.-> H[(Docker Hub<br/>dishalahoti/jenkins-nodejs-demo)]
    G --> I((Live App<br/>EC2:3000))
```

---

## Automated Workflow Sequence

```mermaid
sequenceDiagram
    actor Dev as Developer
    participant GH as GitHub (dishalahoti16)
    participant JK as Jenkins (EC2:8080)
    participant DH as Docker Hub (dishalahoti)
    participant App as Docker Container (:3000)

    Dev->>GH: git push origin main
    GH->>JK: POST /github-webhook/ (Push Event)
    JK->>GH: Checkout latest source code
    JK->>JK: Build & test Docker image
    JK->>DH: docker login & push :latest
    JK->>App: Stop old container & start new container
    Dev->>App: Access http://<EC2-IP>:3000
```

---

## Tech Stack & Tools

* **CI/CD Automation:** Jenkins (Declarative `Jenkinsfile`)
* **Containerization:** Docker & Docker Hub (`dishalahoti/jenkins-nodejs-demo`)
* **Application Runtime:** Node.js 18 (Alpine) & Express.js
* **Version Control & Trigger:** GitHub (`dishalahoti16/jenkins-nodejs-demo`) + GitHub Webhooks
* **Cloud Infrastructure:** AWS EC2 (Ubuntu Server)

---

## Project Structure

```text
jenkins-nodejs-demo/
├── app.js          # Express web server listening on port 3000
├── package.json    # Project metadata and Express dependency
├── Dockerfile      # Container build instructions (node:18-alpine)
├── Jenkinsfile     # Declarative CI/CD pipeline definition
└── README.md       # Project documentation, diagrams, and execution proof
```

---

## Pipeline Stages (`Jenkinsfile`)

1. **Checkout:** Clones the latest commit from the `main` branch of `dishalahoti16/jenkins-nodejs-demo`.
2. **Build:** Builds the Docker image tagged as `dishalahoti/jenkins-nodejs-demo:latest`.
3. **Test:** Executes `node -v` inside an ephemeral container (`--rm`) to validate the built image.
4. **Push to Docker Hub:** Authenticates securely using Jenkins Credentials (`dockerhub-creds`) and pushes the image to Docker Hub.
5. **Deploy:** Stops and removes any existing `jenkins-demo-app` container and starts the updated container on port `3000` (`-p 3000:3000`).
6. **Post Actions:** Logs out of Docker (`docker logout`) after every build regardless of status.

---

## Pipeline Execution Proof

Below is the Jenkins **Stage View** demonstrating an automated webhook-triggered build (`#2`) passing all stages cleanly:

<img width="1910" height="840" alt="jenkins-stage-view png" src="https://github.com/user-attachments/assets/aef3baa3-f9cc-4046-a7d2-16dbdd34fabb" />

---

## Quick Verification on EC2

```bash
docker ps
curl http://localhost:3000
```
