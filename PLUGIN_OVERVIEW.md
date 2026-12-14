Your web app, API and mobile app ship together, but live in separate Git repositories. Put their folders under one BB workspace so you can see the whole project in the sidebar.

### Add repositories as subprojects

Open **Edit workspace** and select the folders that belong together. They appear under the same workspace and keep their own chats and working environments. You don't have to merge their Git histories.

### Choose where the conversation belongs

Start a chat in **main** when the task spans repositories. For API-only work, choose the API subproject and its own environment.

### Review changes in the right repository

Open **Source Control** from a workspace chat and select an available repository. Inspect the diff, stage files and commit in the repo you selected. A subproject chat only shows its own repository.

**Requirements:** BB 0.48.1+, Plugin SDK 0.6.104+, Node.js 24.20.0+ and BB's built-in thread list. No external service or paid account required. [Setup guide](https://github.com/nicolay-i/bb-plugin-multi-repo-git/tree/v0.1.4#compatibility).
