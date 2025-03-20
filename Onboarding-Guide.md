Welcome to the `aucc` repository! This guide will help you get set up and ready to contribute efficiently.

## Prerequisites
Before getting started, ensure you have the following tools installed on your system:

### Required Tools
- **Git**: Version control system for managing code changes.
  - Installation guide: [https://git-scm.com/book/en/v2/Getting-Started-Installing-Git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git)
- **pnpm**: A fast and efficient package manager.
  - Installation guide: [https://pnpm.io/installation](https://pnpm.io/installation)
- **Node.js**: JavaScript runtime required for running the project.
  - Recommended version: `v22.14.0`
  - Installation guide: [https://nodejs.org/en/download/](https://nodejs.org/en/download/)
  - If you want to switch between node versions for other projects, you can use a version manager like [nvm](https://github.com/nvm-sh/nvm) or [volta](https://volta.sh/)

## Setting Up the Project

### 1. Clone the Repository
```sh
# Using HTTPS
git clone https://github.com/UoaWDCC/aucc.git
```

### 2. Navigate into the Project Directory
```sh
cd aucc
```

### 3. Install Dependencies
```sh
pnpm install
```

### 4. Setup Prettier in VS Code
To ensure consistent code formatting, configure Prettier in your editor.

- Follow this guide: [How to Format Code with Prettier in VS Code](https://www.digitalocean.com/community/tutorials/how-to-format-code-with-prettier-in-visual-studio-code)
- Ensure your settings include:
  ```json
  {
    "editor.formatOnSave": true,
    "editor.defaultFormatter": "esbenp.prettier-vscode"
  }
  ```

## Running the Project
To start the development server, run:
```sh
pnpm dev
```

This will launch the application at `http://localhost:3000`.

## Useful Commands

### Linting and Formatting
Run ESLint and Prettier checks:
```sh
pnpm lint  # Lint the project
pnpm format  # Auto-format files
```

### Running Tests
```sh
pnpm test
```

### Building the Project
```sh
pnpm build
```

## Branching Strategy
- **`main`**: Stable production-ready code.
- **`develop`**: Active development branch.
- **Feature branches**: Create feature branches from `develop` using the format `<username>-<issue-number>-<feature-description>`.

Example:
```sh
git checkout -b dyzhuu-123-add-user-auth develop # This checks out a new feature branch from develop for the user authentication feature
```

## Submitting a Pull Request (PR)
1. Push your branch:
   ```sh
   git push origin dyzhuu-123-add-user-auth
   ```
2. Create a PR on GitHub against the `develop` branch.
3. Ensure CI checks pass and request a review.

## Additional Resources
- [GitHub Flow](https://docs.github.com/en/get-started/quickstart/github-flow)
- [pnpm Documentation](https://pnpm.io/)
- [Node.js Documentation](https://nodejs.org/en/docs/)

If you have any questions, feel free to ask in the team chat or open an issue in the repository!