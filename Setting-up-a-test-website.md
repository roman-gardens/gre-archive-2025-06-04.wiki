Note that the following steps require admin rights to the organization and repository.  (Alternatively, an individual user could follow these same steps to set up their own test website under their user account.)

## Create the test repo

Create a new repo for the organization and set up github pages:
- Go to the main org page <https://github.com/roman-gardens/>
- Click "New" to create a new repo
- Name it something like `test-a`
- Make it public
- Add a README file
- Click the "Create repository" button

## Create the test website

- From the new repo, click "Settings" > "Pages" tab (on the left, near the bottom)
- Source = Deploy from a branch
- Under "Branch", change "None" to the "main" branch
- Click "Save"

The site URL will be something like <https://roman-gardens.github.io/test-a/>  
Go ahead and test it out in your browser.  If it doesn't appear right away, wait a few moments and reload the page.  Once it is ready, the site will initially just have the name of the repo ("test-a").


## Set up deployment keys

We need to set up deployment keys so that the test site has permissions to be deployed from the main repo.

From a command line, you can generate a pair of keys with the following command:

```sh
ssh-keygen -t rsa -b 4096 -C "roman-gardens" -f mykeys -N ""
```

You should now have 2 new files in your current directory:
- mykeys (private key)
- mykeys.pub (public key)

Add the private key to the source repo:
- Go to the source repo <https://github.com/roman-gardens/gre>
- Settings > Secrets and variables > Actions > "New repository secret"
- Set the name to something like `ACTIONS_DEPLOY_KEY_TEST_A`
- Set the value to the entire contents of the `mykeys` file
- Click the "Add secret" button

Add the public key to the test repo:
- Go to the new test repo <https://github.com/roman-gardens/test-a>
- Settings > Deploy Keys > Add deploy key
- Set the title to something like `ACTIONS_DEPLOY_KEY_TEST_A`
- Set the key to the entire contents of the `mykeys.pub` file
- Check the box to "Allow write access"
- Click the "Add key" button

## Create a GitHub action

Next we'll create a GitHub action that can be used to deploy the test website:
- Go back to the source repo <https://github.com/roman-gardens/gre>
- Add a new file called something like `.github/workflows/publish-test-a.yml` that contains the following code, making sure to replace the 4 occurrences of "test-a" and "TEST_A" with whatever you called your new repo:

```yaml
name: publish to test-a website repo

on:
  workflow_dispatch:
    branches:
      - main  # User can select branch to deploy when running the action

jobs:
  build-deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          submodules: false
          fetch-depth: 0

      - name: Setup Hugo
        uses: peaceiris/actions-hugo@v3
        with:
          hugo-version: '0.145.0'
          # extended: true

      - name: Build
        run: hugo --minify --baseURL "https://roman-gardens.github.io/test-a/"

      - name: Deploy
        uses: peaceiris/actions-gh-pages@v4
        with:
          deploy_key: ${{ secrets.ACTIONS_DEPLOY_KEY_TEST_A }}
          external_repository: roman-gardens/test-a
          publish_branch: main
          publish_dir: ./docs
          commit_message: ${{ github.event.head_commit.message }}

```

These steps have already been done for `test-a`, but they could be used again to create a secondary test site `test-b`, etc.


## Build the new test website

Now that we have done the hard part of setting everything thing up, it will be fairly easy to regenerate the test website whenever we want to preview a particular branch of the source repo:

* Go to the source repo <https://github.com/roman-gardens/gre>
* Go to the "Actions" tab
* On the left, click on our new workflow called "publish to test-a website"
* On the right, click the "Run workflow" button and select the branch you would like to use (if you are not using a special branch, then select "master" or "main")

It usually takes 3-5 minutes for the process to run, using Hugo to generate the website files.  The page will automatically update when the process is complete.  After it finishes, it still might take a few more minutes for GitHub to build the actual website from the website files.  So the entire process may take 10 minutes or more.

Check the new test website at <https://roman-gardens.github.io/test-a/> and be sure to do a hard-reload in your browser (CTRL-SHIFT-R) to force it to fetch all the latest files.