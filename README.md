# AI-CodeReview-Lab

Experimental .NET repository for automated AI code review, GitHub Copilot
integration, CI pipelines, and code quality enforcement.

## Goals
- Try out Copilot code review on pull requests
- Enforce analyzers / formatting in CI (GitHub Actions)
- Compare AI review feedback against human review

## Prerequisites
- .NET 8 SDK
- GitHub Copilot enabled for the repo

## Getting Started
```bash
git clone https://github.com/adarsh-skywalkglobal/AI-CodeReview-Lab.git
cd AI-CodeReview-Lab
dotnet build
dotnet test
```

## Repository Structure
| Folder | Purpose |
|---|---|
| `src/` | Sample application code |
| `tests/` | Unit tests |
| `.github/workflows/` | CI pipelines |
| `.github/copilot-instructions.md` | Rules Copilot follows when reviewing |

## Contributing
Create a feature branch, open a PR, and wait for CI + Copilot review to pass.
