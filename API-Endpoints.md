InkTail is built on modern a webstack that uses Next.js 14.2.1 and uses the new App router configuration within Next.js. This allows us to easily manage and write backend API TS files and logic right within the same front end repo as well as easily add new endpoint.


## Testing APIs
To easily test API endpoints its highly recommended to use an API dev platform. Insomnia is a good one.

### Calling InkTail API

Most backend API's are protected by authentication using access tokens from the user's client/browser. Currently, Most requests will require users to be logged into or authenticated via Discord OAuth.

The authentication flow is as follows:

1. Users authorize Discord
2. Discord generates and sends an access token back to supabase.
3. Supabase stores user data from Discord and creates a authorized user and a UUID in the authroization users
4. InkTail uses Supabase to then automatically INSERT a new row into the InkTail `users` table using the UUID generated from step 3. The Client also stores and listenes for changes while keeping the access token valid and or refreshing it using Supbase API.
5. The user will be directed to /setup to fill out form data that will then use the access token to identify said user to complete account setup by storing form data in the `users` table.

