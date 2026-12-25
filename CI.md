# Backend CI pipeline

This repository uses GitHub Actions for continuous integration and publishes
container images to Amazon ECR. Application source code and Docker build
definitions are unchanged by this CI configuration update.

## Workflow

- Runs on pushes to `main` and manual `workflow_dispatch`.
- Installs dependencies with `npm ci`.
- Runs the repository's existing unit tests.
- Builds the application Docker image.
- Scans the built image with Trivy for HIGH and CRITICAL vulnerabilities.
- Authenticates to AWS using GitHub OIDC (short-lived credentials).
- Pushes the already-scanned image to its dedicated ECR repository.
- Publishes the immutable image digest and commit metadata as a 30-day
  GitHub Actions artifact.

## Backend migration image

The backend workflow also builds the Dockerfile's `migrate` target and scans
it with Trivy. After both backend and migration image scans pass, it publishes
both images to ECR using the same unique commit/run tag:

- `devsync-backend`
- `devsync-migration`

The release artifact contains both immutable digest references:
`BACKEND_IMAGE` and `BACKEND_MIGRATION_IMAGE`. A backend release must use
the matching migration image. The CI workflow builds and publishes the migration
image; it does not execute database migrations. The GitOps deployment stage will
run the migration image as a Kubernetes Job before the matching backend rollout.


## ECR configuration

- AWS account: `307305050219`
- Region: `ap-southeast-2`
- Registry: `307305050219.dkr.ecr.ap-southeast-2.amazonaws.com`
- Repository: `devsync-backend`, `devsync-migration`
- Image tags: `sha-<commit>-<run-id>-<attempt>`
- ECR tags are immutable; each workflow attempt receives a unique tag.
- ECR scan-on-push is also enabled by Terraform.

No Docker Hub username, Docker Hub token, AWS access key, or runtime application
secret is required in GitHub repository secrets. The workflow assumes the
IAM role `arn:aws:iam::307305050219:role/devsync-github-actions-ecr-push`
through GitHub's OIDC provider.

## AWS prerequisite

The ECR Terraform root must be applied before running the publishing workflow.
It creates the ECR repositories, GitHub OIDC provider, and IAM role. The IAM
trust policy must allow this repository's exact `main` branch subject.
The first workflow run will fail at AWS authentication or ECR push if those
resources have not yet been created.

## Release output

A successful main-branch run uploads a `release-<service>-<commit>` artifact
containing `release.env`. The image values are immutable ECR digest references,
not mutable tags. The artifact is a CI handoff; it does not itself deploy to EKS.

The GitOps repository's Helm values and Argo CD handle deployment separately.
The deployment stage will consume the approved image references in a later step.
