Welcome to the GRE wiki, which will contain documentation for creating, editing, and publishing content for the Gardens of the Roman Empire.

# Technology/Workflow Overview

* **[Atom](https://atom.io/)** is used to write garden articles as **Markdown** documents
    * Articles are saved within geographically-organized directories under /content/province/
    * Images can be added within an "images" subdirectory and linked from the document
    * Atom also integrates directly with GitHub, making it easier to share your edits
* **[Hugo](https://gohugo.io/getting-started/installing/)** is used to locally preview the site and check for coding or rendering errors
* **[Git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git)** is used to update the user's personal fork of the repo
* **[GitHub](https://github.com/)** hosts the main repo, and is used to manage updates
    * You will need to create a free GitHub account
    * When ready, the user creates a pull request (PR)
    * An admin or editor reviews the PR before merging into the main repo
    * An admin runs a **GitHub** Action to publish to the test website https://roman-gardens.github.io/gre-website-test/
    * If all looks good, the admin runs a GitHub Action to publish to the public website https://roman-gardens.github.io/



