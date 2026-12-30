# Learning Notes: AWS DevOps and CI/CD

## Version control
Version control records changes to files, so you can see history, undo mistakes and work together. Git is a distributed system: a normal clone has the full history. GitHub hosts Git repositories and adds pull requests, issues and Actions.

## Git basics
| Command | What it does |
|---|---|
| `git init` / `git clone URL` | Create or copy a repository |
| `git status` | Show changed files |
| `git add .` | Stage changes |
| `git commit -m "msg"` | Save a snapshot |
| `git branch name` / `git switch name` | Create or change branch |
| `git merge name` | Combine branches |
| `git pull` / `git push` | Download or upload commits |

Flow: working directory, staging area, local repository, remote repository.

## CI/CD
- **Continuous Integration:** merge code often; each change is built and tested automatically.
- **Continuous Delivery:** every passing change is ready to release, with a manual approval.
- **Continuous Deployment:** every passing change is released automatically.
- **Pipeline stages:** source, build, test, deploy.

## AWS CI/CD services
| Service | Role |
|---|---|
| CodePipeline | Connects and runs the stages |
| CodeBuild | Builds and tests code |
| CodeDeploy | Deploys to EC2, Lambda or ECS |

This project uses GitHub Actions for the pipeline and GitHub Pages for hosting. The AWS services above were studied, not deployed.

## Security
The pipeline uses only the permissions it needs: `pages: write` and `id-token: write` for the deploy job. No access keys or passwords are stored in the repository. For AWS deployments, OIDC can similarly give a workflow short-lived credentials.
