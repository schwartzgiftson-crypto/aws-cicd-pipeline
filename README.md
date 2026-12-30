# AWS CI/CD Pipeline: GitHub Actions to Amazon S3

A basic pipeline that tests a static page and deploys it to S3 on every push to `main`.

## Workflow

```mermaid
flowchart LR
  A[git push] --> B[GitHub Actions] --> C[Test] -->|pass| D[Assume IAM role via OIDC] --> E[Upload to S3] --> F[Live website]
```

- Push to `main`: test, then deploy.
- Pull request: test only.
- If the test fails, nothing is deployed.

## Files
| File | Purpose |
|---|---|
| `index.html` | The website |
| `.github/workflows/deploy.yml` | The pipeline |
| `LEARNING_NOTES.md` | Module notes |

## Setup

1. **S3:** Create a bucket in `ap-south-1`. Enable static website hosting with `index.html` as the index document. Turn off Block Public Access for this bucket and add this bucket policy:
```json
{"Version":"2012-10-17","Statement":[{"Effect":"Allow","Principal":"*","Action":"s3:GetObject","Resource":"arn:aws:s3:::BUCKET/*"}]}
```
2. **IAM identity provider:** Add an OpenID Connect provider (skip if it exists).
   - URL: `https://token.actions.githubusercontent.com`
   - Audience: `sts.amazonaws.com`
3. **IAM role:** Create a role with this trust policy:
```json
{"Version":"2012-10-17","Statement":[{"Effect":"Allow",
"Principal":{"Federated":"arn:aws:iam::ACCOUNT_ID:oidc-provider/token.actions.githubusercontent.com"},
"Action":"sts:AssumeRoleWithWebIdentity",
"Condition":{"StringEquals":{
"token.actions.githubusercontent.com:aud":"sts.amazonaws.com",
"token.actions.githubusercontent.com:sub":"repo:USER@OWNER_ID/REPO@REPO_ID:ref:refs/heads/main"}}}]}
```
   Repositories created after 15 July 2026 need the numeric IDs shown above. Open `https://api.github.com/repos/USER/REPO` (public repo): the top `id` is REPO_ID and `owner.id` is OWNER_ID. For older repositories, use `repo:USER/REPO:ref:refs/heads/main`.

4. **Role permission** (inline policy):
```json
{"Version":"2012-10-17","Statement":[{"Effect":"Allow","Action":"s3:PutObject","Resource":"arn:aws:s3:::BUCKET/index.html"}]}
```
5. **GitHub:** Settings > Secrets and variables > Actions.
   - Secret `AWS_ROLE_ARN`: the role's ARN
   - Variable `S3_BUCKET`: the bucket name
6. Push a change to `main` and watch the **Actions** tab.

## Cleanup
Delete the bucket and IAM role when the task is reviewed.
