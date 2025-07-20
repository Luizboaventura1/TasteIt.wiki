# What's the Key Files page?
This page provides a detailed explanation of the key files essential for the application's proper functioning.

## `src/lib/AppInitializer.tsx`:
When the application is initialized, the `AppInitializer` file loads the user data into the reducer `src/store/User/userReducer.ts` if the user is logged in. This way it is simpler to manage the general loading of data into the store through a main file.

## `src/store/`:
There are two main reducers in the application, one of which is `User/` and the other is `SpotlightRecipes/`. In the User folder, the asynchronous functions are stored in the `thunks/` folder. In addition, all specific types are stored in the `types/` folder and the synchronous functions are stored in the same file as the reducer. This way, it is better to avoid large files and make the code easier to read and maintain.

![image](https://github.com/user-attachments/assets/3392df02-9645-43fd-94aa-b300379e8514)

## `src/components/features/ClientLayout.tsx`
This file serves as the main client-side layout for the application. Its primary responsibility is to **initialize and provide the Redux store** to all child components, making the global application state accessible throughout the component tree. It also acts as an entry point for application-wide initializations via the `AppInitializer` component.

### How It Works

The `ClientLayout.tsx` component wraps the entire application (`children`) with essential providers and initialization logic.

1.  **Redux Store Provision:**
    * It imports the `store` object, which is the configured Redux store, from `@/store`.
    * The `<Provider>` component from `react-redux` then receives this `store` as a prop. This makes the Redux store available to all descendant components, enabling them to dispatch actions and subscribe to state changes.

2.  **Application Initialization:**
    * It includes the `<AppInitializer>` component from `@/lib/AppInitializer`. This component is designed to handle any application-level setup tasks that need to occur before the main application content is rendered (e.g., loading configurations, user authentication checks, etc.). The `children` (your application's components) are passed as children to `AppInitializer`, ensuring these initializations complete first.
