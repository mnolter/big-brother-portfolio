# Safe Public Publishing Guide

Use this branch when the repository is intended for recruiters or portfolio review without exposing private source code.

## Recommended Option

Create a separate public repository with only this portfolio branch content.

Benefits:

- No private implementation history.
- No accidental exposure of model files, local databases or source code.
- Clear recruiter-facing presentation.

## If Using This Same Repository

Before making the repository public:

1. Make `public-portfolio` the default branch in GitHub settings.
2. Remove or protect private source branches from the public repository.
3. Confirm that `main` is not visible publicly if it contains implementation code.
4. Check repository history for accidental sensitive data.
5. Keep real screenshots, local databases, trained models and camera captures out of Git.

## Safe Assets

This branch uses synthetic screenshots only. They do not contain:

- Real camera footage.
- Real faces.
- Private customer data.
- Biometric photos.
- Local database files.
- Source code.

