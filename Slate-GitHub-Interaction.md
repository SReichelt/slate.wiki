This page aims to document how Slate uses the GitHub API.

All of these different cases should be tested after making changes to the workflow in Slate.

# User not logged in

If the user isn't logged in, we obviously don't use the GitHub API at all.

Note that logging in always results in a page refresh since we first redirect to GitHub and GitHub then redirects back. Although this could be done differently, we would need to reload the entire library anyway in many cases. So the standard solution is actually the most convenient: From the point of view of the web app, the logged in user never changes as long as the app is running (although logging out is possible without a page refresh).

## Debug build

In a debug build, content is served from the local clone of the repository under `data/libraries`, via the local web server. Submissions are sent to the server, which just overwrites the local file.

## Release build

In a release build, we cannot assume that the server has a copy of the library under `data/libraries`. Therefore, the frontend fetches the library directly from https://raw.githubusercontent.com/.

Submissions, however, are sent to the server via the same API as in the debug build. The server then forwards them by email.

# User logged in

# After logging out