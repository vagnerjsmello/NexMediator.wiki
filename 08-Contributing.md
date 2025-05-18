<p align="left">
  <img src="assets/logo-nexmediator.png" alt="NexMediator Logo" width="100"/>
</p>

# 🤝 Contributing to NexMediator

We welcome contributions of all types — from fixing typos to building new features or improving documentation.

Whether you're a first-time contributor or an experienced OSS maintainer, thank you for supporting NexMediator! ⭐

---

## 🌟 How to support the project

Even if you're not ready to contribute code yet, you can:

- Star the repository
- Share it with your team
- Use it in your own projects
- Report issues or ideas for improvement
- Help improve the documentation

---

## 🚀 Contribute Code

### Step 1 — Fork and Clone

1. Fork the repository to your GitHub account
2. Clone your fork locally:

```bash
git clone https://github.com/vagnerjsmello/NexMediator.git
```

### Step 2 — Create a Branch

All contributions must be made from a **feature branch** (never directly on `main` or `develop`):

```bash
git checkout -b feature/<short-description>
```

Examples:

- `feature/add-stream-request-support`
- `feature/improve-caching-logging`

### Step 3 — Make your changes

Follow the existing structure and use:

- `/// <summary>` in English for all public types/methods
- Clean naming conventions (`PascalCase`, `camelCase`, etc.)
- One responsibility per handler, behavior, or validator

### Step 4 — Commit using Conventional Commits

Example formats:

- `feat: add CreateAuctionCommand`
- `fix: correct TransactionBehavior error`
- `docs: improve README and examples`
- `chore: bump version to 1.2.0`

### Step 5 — Push and Create a PR

```bash
git push -u origin feature/<your-feature>
```

Then open a **Pull Request to the `develop` branch** with a clear description.



## 🧪 Tests and Docs

If you add a new behavior, command, or pattern:

- Include tests if applicable
- Update documentation examples if needed

We aim to keep NexMediator **lean, composable, and focused** — so contribute in ways that improve usability or extensibility.



## ✅ Branch Strategy

| Branch        | Description                      |
|---------------|----------------------------------|
| `main`        | Stable production code (NuGet)   |
| `develop`     | Active development integration   |
| `feature/*`   | Individual features or fixes     |



## 💬 Questions or Suggestions?

Open an issue with your idea, question, or proposal. We're happy to discuss improvements.



Thank you for making NexMediator better! 

Vagner Mello
May, 06, 2025
