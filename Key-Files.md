# What's the Key Files page?
This page provides a detailed explanation of the key files essential for the application's proper functioning.

## `src/pages/AppInitializer.tsx`:
When the application is initialized, the `AppInitializer` file loads the user data into the reducer `src/store/User/userReducer.ts` if the user is logged in. This way it is simpler to manage the general loading of data into the store through a main file.

## `src/store/`:
There are two main reducers in the application, one of which is `User/` and the other is `SpotlightRecipes/`. In the User folder, the asynchronous functions are stored in the `thunks/` folder. In addition, all specific types are stored in the `types/` folder and the synchronous functions are stored in the same file as the reducer. This way, it is better to avoid large files and make the code easier to read and maintain.

![image](https://github.com/user-attachments/assets/3392df02-9645-43fd-94aa-b300379e8514)