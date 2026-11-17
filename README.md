# Lab01: Nimbus Identity Console (IAM on the AWS free tier)

Four Flask microservices on one free-tier EC2 instance manage the IAM lifecycle of a 10-person
company (scales to 100). S3 holds the registry and audit log, Secrets Manager holds credentials,
and one IAM role per service enforces least privilege.

## Tests (no AWS account, no cost)
    ./run_tests.sh unit
    ./run_tests.sh integration
    ./run_tests.sh             # both

## Git repository
    ./scripts/create_repo.sh                                    # local repo named after this folder (Lab01)
    GITHUB_USER=you GITHUB_TOKEN=... ./scripts/create_repo.sh   # also creates a public GitHub repo and pushes

Nothing secret is stored in this repository.
