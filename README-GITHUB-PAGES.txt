CampusFind - GitHub Pages upload

Upload the CONTENTS of this folder to the ROOT of your GitHub repository.
Make sure index.html is at the repository root (not inside another folder).

This publishes the static website interface only. The original project uses a
C++ backend on port 8080 for item reports, browsing/search data, claims, contact
messages, and dashboard statistics. GitHub Pages cannot run the C++ server or
its .exe file, so those dynamic features will not work on GitHub Pages alone.
To make them work online, deploy the C++ backend separately to a server that
supports it, then change the API constant at the top of js/script.js to that
backend's public HTTPS URL and configure the backend to allow requests from
your GitHub Pages domain (CORS).
