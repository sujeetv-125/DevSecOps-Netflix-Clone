# Netflix Clone — DevSecOps Pipeline

A Jenkins pipeline project exploring CI/CD automation and security scanning around a Netflix-style web application. The pipeline integrates source checkout, SonarQube analysis, OWASP Dependency-Check, Trivy scans, Docker image publishing, and deployment steps.

> **Project status:** The checked-in `Jenkinsfile` currently checks out the application source from the upstream repository `Aj7Ay/Netflix-clone`. This repository contains the pipeline definition; do not assume the application source or every deployment/monitoring configuration is maintained here.

## Pipeline overview

```text
Jenkins job
    |
    v
Clean workspace
    |
    v
Checkout application source (Aj7Ay/Netflix-clone)
    |
    v
SonarQube analysis and quality-gate check
    |
    v
Install dependencies
    |
    v
OWASP Dependency-Check + Trivy filesystem scan
    |
    v
Build Docker image with the browser-visible TMDB key
    |
    v
Trivy image scan (HIGH/CRITICAL findings fail the build)
    |
    v
Push versioned and latest image tags
    |
    v
Docker container deployment
    |
    v
Kubernetes manifest apply
```

## Tools referenced by the Jenkinsfile

| Area | Tool |
|---|---|
| CI/CD | Jenkins |
| Source checkout | Git |
| Code analysis | SonarQube |
| Dependency scanning | OWASP Dependency-Check |
| Filesystem and image scanning | Trivy |
| Container build and registry | Docker, Docker Hub |
| Container orchestration | Kubernetes |

The Jenkins agent is configured to use JDK 17 and Node.js 22, plus configured Jenkins installations for Sonar Scanner and Dependency-Check.

## Jenkins configuration

The current pipeline expects these Jenkins tools, plugins, and credentials to be configured:

- Tools: `jdk17`, `node22`, `sonar-scanner`, and `DP-Check`.
- SonarQube server configuration: `sonar-server`.
- Credentials: `Sonar-token`, `docker`, `k8s`, and a Secret Text credential with ID `TMDB_API_KEY`.
- Plugins/steps used: Workspace Cleanup, NodeJS, SonarQube Scanner, OWASP Dependency-Check, Docker Pipeline, Kubernetes CLI, and Email Extension.

Credential IDs are case-sensitive and must match the Jenkins configuration.

## Running the pipeline

1. Configure a Jenkins Pipeline job for this repository.
2. Configure the tools, plugins, server connection, and credentials listed above.
3. Ensure the Jenkins agent has Docker, Trivy, and the required Kubernetes access.
4. Run the job and inspect the console output and generated scan reports.

The Jenkinsfile currently checks out the upstream application repository on its `main` branch, builds the Docker image, pushes `sujeetv/netflix:latest`, and applies Kubernetes manifests from the checked-out workspace's `Kubernetes` directory.

## Security notes and current limitations

- The TMDB key is now read from the Jenkins Secret Text credential `TMDB_API_KEY`; no literal key should be stored in the Jenkinsfile.
- The Docker build passes the TMDB value as a build argument because the upstream Vite frontend embeds it in browser code. It is therefore a public client key, not a private server secret. Restrict it in the TMDB account where possible; never reuse this pattern for private credentials.
- The TMDB credential is scoped to the Docker-build stage, so dependency installation scripts do not receive it.
- The upstream application checkout is pinned to commit 0dd1f875ad06bcc25b780458fab12de3dc69e36c instead of tracking a moving branch.
- The SonarQube quality gate uses `abortPipeline: true`, so a failed gate stops the pipeline.
- OWASP Dependency-Check is configured with `--failOnCVSS 7`.
- Trivy filesystem and image scans now fail the pipeline on HIGH or CRITICAL findings.
- The image is scanned locally before it is pushed to the registry.
- The pipeline deploys to both a Docker container and Kubernetes. Review the target host and Kubernetes context before running it.
- The Jenkinsfile includes an email notification destination. Review it and update it if needed before using the pipeline.

**Credential rotation:** A TMDB API key was previously committed directly in the Jenkinsfile. Removing it from the latest version does not remove it from Git history or copies of the repository. Rotate/revoke that key in the TMDB account, update the Jenkins Secret Text credential `TMDB_API_KEY`, and review repository history before treating the old value as safe.

## Next improvements

- Use BuildKit secret mounts or a safer application configuration strategy instead of passing secrets as Docker build arguments.
- Make the SonarQube quality gate fail the build when policy requires it.
- Configure Trivy exit codes and severity thresholds so findings can block deployment.
- The pipeline upgrades the pinned upstream Docker builder from Node 16 to Node 22 and uses a frozen Yarn lockfile install. Configure a Jenkins NodeJS tool named `node22`.
- Separate image build, registry push, and deployment into independently controlled stages.
- Add tests and a reproducible local development setup.
