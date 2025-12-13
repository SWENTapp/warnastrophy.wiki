Welcome to the Warnastrophy wiki!

## Table of Contents
## Conventions
### Commit types

- `feat:` Adds a new feature (corresponds to a minor version bump).
- `fix:` Bug fix (patch version bump).
- `refactor:` Code change that does not add a feature or fix a bug (performance, readability, etc.).
- `docs:` Documentation-only changes.
- `style:` Changes to formatting, whitespace, or punctuation that do not affect functionality.
- `test:` Adding or correcting tests.
- `chore:` Changes related to tools, build, or maintenance that do not affect production code.
- `perf:` Performance improvements.
- `build:` Changes to the build system or external dependencies.
- `merge:` Merge a branch.
- `CI:` Changes to continuous integration configuration.

### Key rules

- **Prefix:** All commits start with the type in lowercase, followed by a colon and a space (e.g., `fix: `).
- **Subject:** A short, imperative description of the change (e.g., `feat: add user profile`).
- **Body:** A more detailed explanation can be added after the subject, separated by a blank line.
- **Breaking Changes:** Explicitly mention in the commit body with the keyword `BREAKING CHANGE:` followed by the description.

### Branches
- Convention: `feature/prefix-descriptive-name` (e.g., `fix/map-crash-bug`).

[Code Review Process](https://github.com/SWENTapp/warnastrophy/wiki/Code-Review-Process)

## Organisation

### Working method

- **Scrum** : agile sprint management.
- **Product Owner** et **Scrum Master** : 1 for each sprint, rotating roles in each sprint.
- **Maintainers** : 3 coachs (Jérémy, Luna, Professor Candea).

### Communication

- **Coach** : Discord.
- **Team** : WhatsApp canal.
- **Daily Scrum** : 2 times a week on discord.

### Contribution Process (CLI)

- **Pull Request** : at least 1 review required.
- **Tests** : all tests must pass with a minimal coverage of 80%.

### Tools

- **SonarCloud** : Code quality and coverage analysis.
- **CI/CD** : Github Actions automation.

#### Actions

**Build Signed Release APK**  
Automates the creation of a signed Android APK for production:  
- Triggered on push or manually.
- Retrieves secrets (keystore, Firebase config, local properties).
- Builds the signed APK with Gradle.
- Uploads the APK as a downloadable artifact.

**Android CI**  
Automates continuous integration on each push or PR:  
- Prepares the environment (JDK, caches, secrets).
- Checks code formatting.
- Builds the application.
- Runs unit and instrumentation tests.
- Generates and uploads the coverage report.
- Sends results to SonarCloud for quality analysis.
## Users
Warnastophy is intended for any user, but is especially useful for those living in dangerous areas or visiting risky places, such as climbing sites, off-piste zones, or regions affected by natural disasters.
## Figma
- figma of warnastophy: https://www.figma.com/team_invite/redeem/NSv7YeZKUNalLSsFQN0U6O
[Figma mockup](https://www.figma.com/team_invite/redeem/NSv7YeZKUNalLSsFQN0U6O)
## Architecture
<img width="999" height="886" alt="image" src="https://github.com/user-attachments/assets/567518f7-10b5-45b8-a115-bc8195c0fd60" />


## Credits
Some sections of this documentation were generated using [ChatGPT](https://chatgpt.com/), an AI language model developed by OpenAI, to improve readability and detail.
