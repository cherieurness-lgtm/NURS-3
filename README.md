# Synchronized Cultural Care Teleprompter

This project is timed to 4 minutes 50 seconds and uses a Netlify Function plus Netlify Blobs
to synchronize the host's start, pause, reset, and slide navigation across viewers' phones.

## Deploy
1. Create a free GitHub repository.
2. Upload all files and folders from this project.
3. In Netlify, choose Add new site > Import an existing project > GitHub.
4. Select the repository and deploy. Netlify reads netlify.toml automatically.
5. Open the deployed URL. The host chooses Create as Host and shares the session code.
6. Everyone else opens the same URL, enters the code, and chooses Join as Viewer.

Do not use Netlify's basic static drag-and-drop screen: this project contains a serverless
function and npm dependency, so deploy it through GitHub/imported repository.
