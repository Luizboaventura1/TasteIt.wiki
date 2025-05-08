# Overview - TasteIt Documentation

This document provides a comprehensive overview of the TasteIt project, including its functionality, folder structure, business rules, and recommended best practices.

## Installation

Follow these steps to set up the TasteIt project on your local machine:

1.  **Fork the Repository:**
    * Begin by forking the TasteIt repository. You can do this by clicking the "Fork" button located in the top right corner of the repository page on GitHub. This action will create a personal copy of the repository under your GitHub account.

2.  **Clone the Repository:**
    * Next, clone the forked repository to your local development environment using the `git clone` command. Replace `git@github.com:Luizboaventura1/TasteIt.git` with the actual SSH or HTTPS URL of your forked repository. After cloning, navigate into the project directory.

    ```bash
    git clone git@github.com:Luizboaventura1/TasteIt.git
    cd TasteIt
    ```

3.  **Install Dependencies:**
    * Install the necessary Node.js dependencies for the project using npm (Node Package Manager).

    ```bash
    npm install
    ```

4.  **Run Development Server:**
    * Start the development server to run the TasteIt application locally.

    ```bash
    npm run dev
    ```

5.  **Firebase Configuration:**
    * To integrate with Firebase, you need to set up the following Firebase services for your project:
        * **Firestore:** A NoSQL document database for storing application data.
        * **Cloud Storage:** For storing user-uploaded files, such as recipe images.
        * **Google Authentication:** To handle user sign-in and authentication.
    * Within your Firebase project console, create the following Firestore collections:
        * `users`: This collection will store user-related data.
        * `recipes`: This collection will store information about the recipes in the application.

6.  **Configure Firebase in the Project:**
    * Install the Firebase JavaScript SDK as a project dependency.

    ```bash
    npm install firebase
    ```
    * Configure your Firebase project credentials by creating a `.env.local` file in the root of your project. Populate this file with the environment variables as shown in the `.env.template` file (provided below for reference). **Ensure you replace the `XXXXXXXXXXX` placeholders with your actual Firebase project credentials.**

    ```
    NEXT_PUBLIC_FIREBASE_API_KEY=YOUR_API_KEY
    NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN=YOUR_AUTH_DOMAIN
    NEXT_PUBLIC_FIREBASE_PROJECT_ID=YOUR_PROJECT_ID
    NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET=YOUR_STORAGE_BUCKET
    NEXT_PUBLIC_FIREBASE_MESSAGING_SENDER_ID=YOUR_MESSAGING_SENDER_ID
    NEXT_PUBLIC_FIREBASE_APP_ID=YOUR_APP_ID
    ```