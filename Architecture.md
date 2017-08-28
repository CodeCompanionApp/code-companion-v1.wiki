A place to coordinate the high level plans and architecture of Code Companion.

## Components

- [ ] 1. **Electron Desktop App** ⚡️ (`@code-companion/desktop-app`) <br>
     This app loads the main UI and allows the user to login (when supported), displays a list of installed (or available) lessons, and allows the user to start and/or continue with a lesson.
- [ ] 2. Local/remote user management (`@code-companion/user-accounts`) <br>
     All things user account management. Includes storing of local user state and preferences, as well as remotely and securely syncing this data to a remote database.
    _Consider separating local and remote packages depending on complexity._
- [ ] 3. Local/remote lesson management (`@code-companion/lessons`)
    - _Consider separating local and remote packages depending on complexity._

