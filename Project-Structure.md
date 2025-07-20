# Project Structure Overview

This document describes the organization of the project's folder structure and its architectural conventions.

## Directory Structure

```plaintext
src/
├── App/            # Application page components (route-level)
├── components/     # Reusable UI components (presentational/dumb components)
├── constants/      # Static data (error messages, labels, configuration values)
├── services/       # Business logic and infrastructure services (API, database, auth)
└── assets/         # Static resources (images, fonts, stylesheets)
```
## Detailed Explanation
### `pages/`
Contains all route-level page components. Each file typically corresponds to a specific application route.

### `components/`
This is where components with and without logic are organized. The ui folder stores components without logic and the features folder stores components with logic.
## `constants/`
Stores immutable application data including:
Error messages and validation texts
Application configuration
Localization strings
Other static reference data

### `services/`
Contains high-level application services that handle:
API communication
Database interactions
Authentication flows
Other business logic operations

### `assets/`
Manages all static resources:
Image files (PNG, SVG, etc.)
Font assets
Global styles (CSS/SCSS)
Other binary assets

## Key Files
See here a detailed explanation of important files that ensure the application works: [Key Files](https://github.com/Luizboaventura1/TasteIt/wiki/Key-Files)

## Features
Documentation of all application features: [Features Doc](https://github.com/Luizboaventura1/TasteIt/wiki/Features)
