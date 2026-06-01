# Contributing to Pickle OS

Thank you for your interest in contributing to **Pickle OS**! Whether you are fixing a bug, proposing a new feature, improving documentation, or helping with testing, your contributions are greatly appreciated. Every bit of help makes Pickle OS better for the entire community.

Please take a moment to read through this guide before submitting your contribution. It will help ensure a smooth and efficient collaboration for everyone involved.

---

## Table of Contents

- [How to Contribute](#how-to-contribute)
- [Branch Structure](#branch-structure)
- [Code Style Guidelines](#code-style-guidelines)
- [Commit Messages](#commit-messages)
- [Pull Request Process](#pull-request-process)
- [Reporting Bugs](#reporting-bugs)
- [Feature Requests](#feature-requests)
- [Code of Conduct](#code-of-conduct)

---

## How to Contribute

We follow a standard fork-and-pull workflow. Here is how to get started:

1. **Fork the repository**
   Navigate to [Pickle OS on GitHub](https://github.com/Brickle-Pickle/Pickle-OS-Ultimate-Edition) and click the **Fork** button to create your own copy of the repository.

2. **Clone your fork**
   ```bash
   git clone https://github.com/YOUR-USERNAME/Pickle-OS-Ultimate-Edition.git
   cd Pickle-OS-Ultimate-Edition
   ```

3. **Add the upstream remote**
   ```bash
   git remote add upstream https://github.com/Brickle-Pickle/Pickle-OS-Ultimate-Edition.git
   ```

4. **Create a feature branch**
   Always branch off from `dev`. Use a descriptive name for your branch:
   ```bash
   git checkout dev
   git pull upstream dev
   git checkout -b feat/your-feature-name
   ```

5. **Make your changes**
   Write your code, add tests if applicable, and make sure everything works correctly.

6. **Push your branch**
   ```bash
   git push origin feat/your-feature-name
   ```

7. **Open a Pull Request**
   Go to your fork on GitHub and open a Pull Request targeting the `dev` branch of the upstream repository. Fill in the PR template with a clear description of your changes.

---

## Branch Structure

Pickle OS uses a structured branching model to maintain stability across releases:

| Branch | Purpose | Stability |
|------------|---------------------------------------------|-----------|
| `main` | Stable releases only. Production-ready code. | Stable |
| `dev` | Active development. All PRs should target this branch. | Moderate |
| `beta` | Pre-release testing. Features merged from `dev` for validation before release. | Testing |
| `snapshot` | Bleeding edge. Latest experimental changes. May be unstable or broken. | Unstable |

**Important notes:**

- **All pull requests must target the `dev` branch.** Direct PRs to `main`, `beta`, or `snapshot` will be closed.
- The `main` branch is updated only when a new stable release is published by the maintainers.
- The `beta` branch is periodically updated from `dev` when a release candidate is being prepared.
- The `snapshot` branch reflects the most recent state of development and may contain incomplete or untested features.

---

## Code Style Guidelines

Consistency is essential for maintainability. Please follow these rules when writing code for Pickle OS:

### Formatting

- **Indentation:** Use 4 spaces. Do not use tabs.
- **No trailing whitespace** at the end of lines.
- **No multiple consecutive blank lines.** Use a single blank line to separate logical blocks.
- **Line length:** Keep lines under 120 characters where possible.

### Naming

- Use **meaningful** variable and function names.
- All variable names, function names, and identifiers must be in **English**.

### Comments

- All comments must be written in **English**.
- Do not use special characters in comments.
- Do not use the `=` character in comments.
- Keep comments concise and relevant. Avoid redundant comments that merely restate the code.

### File Headers

- Each source file should include a **brief header comment** at the top explaining the purpose of the file. For example:

  ```bash
  # network-manager.sh
  # Handles network interface configuration and connectivity checks
  # for both Ethernet and Wi-Fi adapters.
  ```

### General

- Do not use special characters in code or comments.
- Remove all dead code and unused imports before submitting.
- Prefer clarity over cleverness. Write code that is easy to read and understand.

---

## Commit Messages

We follow the [Conventional Commits](https://www.conventionalcommits.org/) specification. Each commit message should have a clear and structured format:

```
<type>: <short description>
```

### Allowed Types

| Type | Description |
|------------|-------------------------------------------------|
| `feat` | A new feature |
| `fix` | A bug fix |
| `docs` | Documentation changes only |
| `refactor` | Code restructuring without changing behavior |
| `test` | Adding or updating tests |
| `chore` | Maintenance tasks (build, CI, dependencies, etc.) |

### Examples

```
feat: add Wi-Fi auto-connect for GPIO boards
fix: resolve memory leak in IoT sensor polling
docs: update installation guide for Raspberry Pi 5
refactor: simplify network configuration module
test: add unit tests for package manager wrapper
chore: update CI pipeline to use latest Armbian base
```

### Rules

- Use lowercase for the type and description.
- Do not end the description with a period.
- Keep the subject line under 72 characters.
- Use the imperative mood (e.g., "add feature" not "added feature").
- If needed, add a blank line after the subject and write a more detailed body explaining the "why" behind the change.

---

## Pull Request Process

A well-prepared pull request helps maintainers review and merge your work faster. Please follow these guidelines:

### Before Submitting

- Make sure your branch is up to date with `dev`:
  ```bash
  git fetch upstream
  git rebase upstream/dev
  ```
- Test your changes thoroughly. If your change affects GPIO board functionality, test on the relevant hardware if possible.
- Run any existing linters or test suites and ensure they pass.
- Remove any debug statements, temporary files, or commented-out code.

### PR Requirements

Your pull request **must** include:

1. **A clear title** following the conventional commit format (e.g., `feat: add Bluetooth pairing module`).
2. **A detailed description** explaining:
   - What the change does.
   - Why it is needed.
   - How it was tested.
3. **References to related issues**, if applicable (e.g., `Closes #42`).
4. **Screenshots or logs** if the change affects the UI or produces visible output.

### Review Process

- At least one maintainer must approve the PR before it can be merged.
- Maintainers may request changes. Please address feedback promptly and push updates to the same branch.
- Be respectful and constructive during code review discussions.
- Once approved, a maintainer will merge your PR into `dev`.

---

## Reporting Bugs

Found a bug? We want to know about it. Please open an issue on our [GitHub Issues](https://github.com/Brickle-Pickle/Pickle-OS-Ultimate-Edition/issues) page.

### Before Filing a Bug Report

- **Search existing issues** to make sure the bug has not already been reported.
- **Check the `snapshot` branch** to see if the bug has already been fixed in the latest development version.

### What to Include

A good bug report should contain:

- **A clear and descriptive title.**
- **Steps to reproduce** the issue, as detailed as possible.
- **Expected behavior** versus **actual behavior.**
- **System information:**
  - Pickle OS version or branch.
  - Hardware (PC, Raspberry Pi 4/5, BTT Pi, VM, etc.).
  - RAM and storage available.
- **Relevant logs or error messages** (use code blocks for formatting).
- **Screenshots** if the issue is visual.

### Example

```
Title: Wi-Fi disconnects after suspend on Raspberry Pi 5

Steps to reproduce:
1. Connect to a Wi-Fi network.
2. Suspend the system (close lid or use menu).
3. Resume the system.
4. Observe that Wi-Fi is disconnected and does not reconnect.

Expected: Wi-Fi should reconnect automatically after resume.
Actual: Wi-Fi remains disconnected. Manual reconnection is required.

System: Pickle OS v1.2.0, Raspberry Pi 5, 4GB RAM.
```

---

## Feature Requests

Have an idea for a new feature? We would love to hear it. Feature requests help shape the future of Pickle OS.

### How to Propose a Feature

1. **Open an issue** on [GitHub Issues](https://github.com/Brickle-Pickle/Pickle-OS-Ultimate-Edition/issues) and label it as a feature request.
2. **Describe the feature** clearly:
   - What problem does it solve?
   - Who would benefit from it?
   - How do you envision it working?
3. **Provide context** such as links, mockups, or examples from other projects.

### Guidelines

- Keep proposals aligned with the Pickle OS philosophy: **privacy, user control, and community**.
- Features that introduce telemetry, data collection, or invasive advertising will not be accepted.
- Be open to discussion. The community and maintainers may suggest alternative approaches.
- If you are willing to implement the feature yourself, mention it in the issue. We will be happy to guide you.

---

## Code of Conduct

We are committed to fostering a welcoming, inclusive, and respectful community. All contributors are expected to follow our Code of Conduct.

Please read the full document here: [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md)

In summary:

- Be respectful and considerate in all interactions.
- No harassment, discrimination, or abusive behavior of any kind.
- Focus on constructive feedback and collaboration.
- Report any unacceptable behavior to the maintainers.

---

Thank you for contributing to Pickle OS. Together, we are building something great.

**Brickle Pickle** and the Pickle OS community
