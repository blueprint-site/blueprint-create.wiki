# User Context in Blueprint Site

## Overview

The `LoggedUserContext` is implemented using React's Context API. It provides the following functionalities:

*   **User Data:** Stores information about the logged-in user (e.g., name, email).
*   **User Preferences:** Stores user-specific preferences.
*   **Authentication:** Handles user login, registration, logout, and OAuth authentication.
*   **Error Handling:** Manages and exposes error states related to authentication.

## Core Components

1.  **`LoggedUserContext` (Context Object):**

    *   Created using `createContext`.
    *   Holds the context value, which includes user data, preferences, authentication functions, and error state.
    *   Initialized with a default value of `null`.

2.  **`LoggedUserProvider` (Context Provider):**

    *   A React component that wraps the part of the application where the user context needs to be available.
    *   Manages the user's state using `useState` for `user`, `preferences`, and `error`.
    *   Provides the context value to its children through `LoggedUserContext.Provider`.
    *   Handles authentication logic (login, register, logout, OAuth).
    *   Fetches the user's data and preferences on initial load using `useEffect`.
    *   Provides functions to update user preferences.

3.  **`useLoggedUser` (Custom Hook):**

    *   A custom React hook that simplifies accessing the context value.
    *   Uses `useContext(LoggedUserContext)` to retrieve the context value.
    *   Throws an error if used outside of a `LoggedUserProvider` to prevent unexpected behavior.
    *   Returns the context value, which includes user data and authentication functions.

## How it Works

1.  **Context Creation:** The `LoggedUserContext` is created to hold the user-related data and functions.

2.  **Providing the Context:** The `LoggedUserProvider` component is used to wrap the application or a specific part of it. This makes the context value available to all child components within the provider.

3.  **State Management:** Inside the `LoggedUserProvider`, the `useState` hook is used to manage the user's state (user data, preferences, and error).

4.  **Authentication:** The `LoggedUserProvider` implements functions for user login, registration, logout, and OAuth authentication. These functions interact with the Appwrite backend to manage user accounts and sessions.

5.  **Data Fetching:** On initial load, the `useEffect` hook in `LoggedUserProvider` fetches the user's data and preferences from Appwrite.

6.  **Accessing the Context:** The `useLoggedUser` hook is used to access the context value in functional components. It returns an object containing the user data, preferences, authentication functions, and error state.

## How to Use

1.  **Wrap Your Application:** Wrap the root of your application (or the relevant section) with the `LoggedUserProvider`:

    ```tsx
    import { LoggedUserProvider } from './src/api/context/loggedUser/loggedUserContext';

    function App() {
      return (
        <LoggedUserProvider>
          {/* Your application content */}
        </LoggedUserProvider>
      );
    }

    export default App;
    ```

2. Access the Context: Use the useLoggedUser hook in any component that needs access to the user context:
```tsx
import { useLoggedUser } from './src/api/context/loggedUser/loggedUserContext';

    function MyComponent() {
      const { user, login, logout } = useLoggedUser();

      return (
        <div>
          {user ? (
            <>
              <p>Welcome, {user.name}!</p>
              <button onClick={logout}>Logout</button>
            </>
          ) : (
            <>
              <p>Please login:</p>
              <button onClick={() => login('email', 'password')}>Login</button>
            </>
          )}
        </div>
      );
    }
    ```

Example
Here's a complete example demonstrating how to use the LoggedUserContext:
 ```tsx
// App.tsx
import React from 'react';
import { LoggedUserProvider, useLoggedUser } from './src/api/context/loggedUser/loggedUserContext';

function MyComponent() {
  const { user, login, logout } = useLoggedUser();

  return (
    <div>
      {user ? (
        <>
          <p>Welcome, {user.name}!</p>
          <button onClick={logout}>Logout</button>
        </>
      ) : (
        <>
          <p>Please login:</p>
          <button onClick={() => login('test@example.com', 'password123')}>Login</button>
        </>
      )}
    </div>
  );
}

function App() {
  return (
    <LoggedUserProvider>
      <MyComponent />
    </LoggedUserProvider>
  );
}

export default App;
 ```
### **Important Considerations**

**Context Scope:**

 Ensure that the L**oggedUserProvider** wraps only the necessary parts of your application to avoid unnecessary re-renders.
Error Handling: Implement proper error handling in your components to gracefully handle authentication failures.

Asynchronous Operations: Be mindful of asynchronous operations when updating the context value. Use async/await to ensure that the state is updated correctly.

Testing: Write unit tests to ensure that the context is working as expected and that the authentication functions are behaving correctly.

# Changelogs

## Intro 

Introduce in version 2.0.0 of blueprint the changelogs features have for goal to let us have a place to display change that have been made to the app when we update it in a page (https://url.com/changelogs).

## How it's work 


### Main page : 

**Changelogs.tsx**  => `src/pages/Changelogs.tsx`


### Components : 

**ChangelogsEditor.tsx** => `src/components/features/changelogs/ChangeLogsEditor.tsx`

**ChangelogList.tsx** => `src/components/features/changelogs/ChangelogsList.tsx`


### Data

Actualy we hard code the changelogs into the file : 

**changelogs.ts** => `src/configs/changelogs.ts` 


## How to use it ? 

You can use the page https://url.com/changelogs/editor to create a **changelogs** and add it into `changelogs.ts`

