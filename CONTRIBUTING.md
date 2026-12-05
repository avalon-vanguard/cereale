# Contributing to Cereale

Thank you for your interest in contributing to Cereale! We welcome all contributions, from bug reports to new features and documentation improvements.

## Development Setup

To get started with development, follow these steps:

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/Avalon-Vanguard/cereale.git
    cd cereale
    ```

2.  **Install dependencies:**
    ```bash
    pnpm install
    ```

3.  **Run the demo:**
    You can run the example script to see the library in action:
    ```bash
    pnpm run demo
    ```

## Project Structure

- `src/`: Contains the source code.
    - `decorators.ts`: Custom decorators (@JsonSerialize, @JsonDeserialize, etc.).
    - `interfaces.ts`: Core interfaces for serializers and deserializers.
    - `utils.ts`: `JsonMapper` utility for serialization and validation.
    - `index.ts`: Public API entry point.
- `src/example.ts`: Demonstrates the usage of the library.

## Coding Guidelines

- **TypeScript:** This project is written in TypeScript. Ensure all new code is properly typed.
- **Documentation:** Use JSDoc for all public functions, classes, and interfaces.
- **Style:** Follow the existing coding style and formatting.
- **Internal Mapping Engine:** The project uses a custom, dependency-free engine for mapping and validation. Do not add external dependencies without project-wide discussion.
- **Validation:** Use internal validation decorators.
- **Transformation:** Leverage the internal `JsonMapper` utility.

## Pull Request Process

1.  Create a new branch for your feature or bug fix: `git checkout -b feat/your-feature-name` or `fix/your-bug-fix`.
2.  Make your changes and ensure the code compiles.
3.  Add or update documentation as needed.
4.  Run the tests to verify your changes: `pnpm test`.
5.  Commit your changes with a descriptive message.
6.  Push your branch to your fork on GitHub and open a Pull Request there. The GitHub repository is a read-only mirror: a Pull Request cannot be merged on GitHub itself. Maintainers apply accepted changes upstream, and they come back through the mirror. People with access to the project's Gitea repository open the Pull Request there instead.

## Bug Reports and Feature Requests

Please open an issue on GitHub to report bugs or suggest new features. Provide as much detail as possible, including steps to reproduce bugs and clear descriptions of feature requests. Issues are read on the mirror and handled on Gitea.

---

By contributing to this project, you agree to abide by the terms of the MIT License.
