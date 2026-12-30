# AWS CI/CD Pipeline

A basic CI/CD pipeline that tests a web page and deploys it on every push to `main`, built with GitHub Actions and GitHub Pages.

**Live site:** https://schwartzgiftson-crypto.github.io/aws-cicd-pipeline/

## Deployment workflow

```mermaid
flowchart LR
  A[git push] --> B[GitHub Actions] --> C[Test] -->|pass| D[Package] --> E[Deploy to GitHub Pages]
```

1. A push to `main` starts the workflow.
2. **Test** checks that `index.html` has a title and a closing tag.
3. **Deploy** runs only if the test passes, and publishes the page.
4. Pull requests are tested but not deployed.

## Files
| File | Purpose |
|---|---|
| `index.html` | The website |
| `.github/workflows/deploy.yml` | The pipeline |
| `LEARNING_NOTES.md` | Module notes, including AWS CI/CD services |

## Setup
In **Settings > Pages**, set **Source** to **GitHub Actions**, then push to `main`.

## Note on AWS
The plan was to deploy to Amazon S3, but my AWS account was suspended, so this version deploys to GitHub Pages. In AWS, the same stages map to CodePipeline (orchestration), CodeBuild (test) and CodeDeploy or S3 (deployment).
