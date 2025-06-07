# Project Structure Overview

This document describes the organization of the project's folder structure and its architectural conventions.

## Main Directory Structure

```plaintext
src/
├── pages/          # Application page components (route-level)
├── components/     # Reusable UI components (presentational/dumb components)
├── constants/      # Static data (error messages, labels, configuration values)
├── services/       # Business logic and infrastructure services (API, database, auth)
└── assets/         # Static resources (images, fonts, stylesheets)
```
### Detailed Explanation
`pages/`:
Contains all route-level page components. Each file typically corresponds to a specific application route.

`components/`:
This is where components with and without logic are organized. The ui folder stores components without logic and the features folder stores components with logic.
`constants/`:
Stores immutable application data including:
Error messages and validation texts
Application configuration
Localization strings
Other static reference data

`services/`:
Contains high-level application services that handle:
API communication
Database interactions
Authentication flows
Other business logic operations

`assets/`:
Manages all static resources:
Image files (PNG, SVG, etc.)
Font assets
Global styles (CSS/SCSS)
Other binary assets

# Main files
## `src/pages/AppInitializer.tsx`:
When the application is initialized, the `AppInitializer` file loads the user data into the reducer `src/store/User/userReducer.ts` if the user is logged in. This way it is simpler to manage the general loading of data into the store through a main file.

## `src/store/`:
There are two main reducers in the application, one of which is `User/` and the other is `SpotlightRecipes/`. In the User folder, the asynchronous functions are stored in the `thunks/` folder. In addition, all specific types are stored in the `types/` folder and the synchronous functions are stored in the same file as the reducer. This way, it is better to avoid large files and make the code easier to read and maintain.
![image](https://github.com/user-attachments/assets/3392df02-9645-43fd-94aa-b300379e8514)
