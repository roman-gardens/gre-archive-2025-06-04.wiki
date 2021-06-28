Welcome to the GRE wiki, which will contain documentation for creating, editing, and publishing content for the Gardens of the Roman Empire.

# Technology/Workflow Overview

* **Atom** (or another text editor) is used to write garden articles as **Markdown** documents
    * Articles are saved within geographically-organized directories under /content/province/
    * Images can be added within an "images" subdirectory and linked from the document
* **Hugo** is used to locally preview the site and check for coding or rendering errors
* **Git** is used to update the user's personal fork of the repo
* **GitHub** hosts the main repo, and is used to manage updates
    * When ready, the user creates a pull request (PR)
    * An admin or editor reviews the PR before merging into the main repo
    * An admin runs a **GitHub** Action to publish to the test website https://roman-gardens.github.io/gre-website-test/
    * If all looks good, the admin runs a GitHub Action to publish to the public website https://roman-gardens.github.io/



