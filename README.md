# Akanni Emmanuel — Cloud & DevOps Portfolio

Personal portfolio for Akanni Emmanuel, a cloud and DevOps engineer and AWS Certified Solutions Architect – Associate working with Terraform, Kubernetes (Amazon EKS) and CI/CD.

## How it's hosted

Netlify serves the site and deploys every push to `main`. There is no build step: `netlify.toml` publishes the repository root and sets the response headers.

The site was first hosted on Amazon S3 behind CloudFront, provisioned with Terraform and deployed by GitHub Actions. That setup has been retired, and its workflow is still in the Git history.

## Repository contents

- `index.html`: the whole site in one self-contained file (styles, scripts and images inlined)
- `netlify.toml`: Netlify configuration

## Run locally

Open `index.html` in a browser. There is no build step.
