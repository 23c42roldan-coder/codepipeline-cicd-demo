# AWS CodePipeline Automated CI/CD Pipeline (github-s3-cicd-pipeline)

End-to-end AWS-native CI/CD pipeline built in **Asia Pacific (Mumbai) `ap-south-1`** that automatically builds, lint-checks, and deploys static web updates to Amazon S3 whenever code is pushed to `main`.

## Architecture & Workflow

**Flow:** `GitHub (main push)` → `AWS CodeConnections (github-cicd-conn)` → `AWS CodePipeline (github-s3-cicd-pipeline)` → `AWS CodeBuild (static-site-build-project)` → `Amazon S3 Static Hosting (codepipeline-deploy-roldan-2026)`

1. **Source Stage:** GitHub App webhook (`github-cicd-conn`) triggers immediately on push to `23c42roldan-coder/codepipeline-cicd-demo` (`main`), outputting `SourceArtifact`.
2. **Build Stage:** AWS CodeBuild (`static-site-build-project`) executes `buildspec.yml` (`install` → `html-validate` lint check in `pre_build` → copies `index.html` into `dist/`), outputting `BuildArtifact`.
3. **Deploy Stage:** Amazon S3 deploy provider extracts `BuildArtifact` (`Extract file before deploy`) directly to `codepipeline-deploy-roldan-2026`.

## Verification Screenshots

### 1. Live Version 1.0 S3 Deployment
![Version 1.0 Live](screenshots/01-v1-live-site.jpeg)

### 2. Automated GitHub Webhook Trigger (git push origin main)
![Pipeline Triggered](screenshots/02-pipeline-v2-triggered.jpeg)

### 3. All Stages Green (Source → Build → Deploy Succeeded)
![Pipeline Green](screenshots/03-pipeline-v2-green.jpeg)

### 4. CodeBuild Phase Execution Summary
![CodeBuild Phases](screenshots/04-codebuild-phases.jpeg)

### 5. Live Version 2.0 Updated Webpage
![Version 2.0 Live](screenshots/05-live-v2-site.jpeg)
