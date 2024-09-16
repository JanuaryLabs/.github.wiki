# Variables

There are two types of variables that are used to configure and customize your project.

### Runtime Variables (aka Environment Variables)

Those are the variables that are available at runtime through the `process.env` object. Typically, you would use those variables to store sensitive information like API keys, database connection strings, etc.

For instance PostgreSQL extension requires a `CONNECTION_STRING` environment variable to connect to the database.

```txt
CONNECTION_STRING=The connection string to the PostgreSQL database.
```

**You are expected to add those variables in your server hosting provider (Vercel, AWS, Fly.io etc) Please see the corresponding documentation for your provider. To see list of required environment variables check the [settings page](/settings)**

_At the moment you cannot change the names of the environment variables. We are planning to add this function in the future._

### Build-time Variables (aka Github Secrets)

Those are the variables that are available during the build process (Github Actions).

For instance if you're deploying to Firebase Functions then you would've to add the `FIREBASE_FUNCTION_PROJECT_ID` and `FIREBASE_FUNCTION_SERVICE_ACCOUNT_KEY` to your Git repository secrets.
