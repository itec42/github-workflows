# arc42 Map: github-workflows

> Maps the files of this `.ai` to the architecture documentation in `tec42-docs`. No documentation project exists for github-workflows; the repository is described inside the platform documentation, `content/Platform/`, and the platform standards that this `.ai` points to are in `content/Platform/08-crosscutting-concepts/` (the index: "Platform Standards: Index").
> Kept current with `pe-update-ai-context` (Platform, chapter 8, development standards, section "Keeping the AI context current").

| .ai file | arc42 section | tec42-docs path |
|---|---|---|
| `context/01-overview.md` | 01 Introduction and Goals | none |
| `context/01-overview.md`, `context/04-principles.md` | 02 Constraints | none |
| `context/01-overview.md` | 03 Context | none |
| `context/03-tech-stack.md` | 04 Solution Strategy | none |
| `context/02-architecture.md`, `context/06-project-structure.md` | 05 Building Blocks | none |
| `context/02-architecture.md`, `scenarios/*` | 06 Runtime View | none |
| `context/12-infrastructure.md`, `context/06-project-structure.md` | 07 Deployment View | `content/Platform/07-deployment-view/03-iac-structure.mdx` (the Terraform upgrade order, in which `github-workflows` is the first step) |
| `context/04-principles.md`, `context/07-development.md`, `context/09-security.md` | 08 Crosscutting Concepts | `content/Platform/08-crosscutting-concepts/04-ci-cd.mdx` and the standards `13-development-standards.mdx` to `16-documentation-standards.mdx` |
| `context/00-quick-start.md`, `context/10-troubleshooting.md`, `workflows/*` | none (operating instructions for developers) | none |
| `context/03-tech-stack.md`, `context/09-security.md` (a merge is live, a release is a tag) | 09 Architecture Decisions | `content/Platform/08-crosscutting-concepts/ADR-020-nobody-pushes-to-main-and-a-release-is-a-tag.mdx` |
| `context/09-security.md`, `context/12-infrastructure.md` (private modules) | 09 Architecture Decisions | `content/Platform/08-crosscutting-concepts/ADR-019-private-terraform-modules-are-fetched-with-a-github-app.mdx` |
| `context/08-testing.md` | 10 Quality Requirements | none |
| *(any phase)* | 11 Risks | `content/Platform/11-risks/02-technical-debt.mdx` |
| `context/99-glossary.md` | 12 Glossary | none |
