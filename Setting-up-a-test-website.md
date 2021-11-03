Note that the following steps require admin rights to the organization and repository.  (Alternatively, an individual user could follow these same steps to set up their own test website under their user account.)

## Create the test site

Create a new repo for the organization and set up github pages:
- Go to the main org page <https://github.com/roman-gardens/>
- Click "New" to create a new repo
- Name it something like `test-a`
- Make it public
- Add a README file
- From the new repo, click "Settings" > "Pages"
- Under "source", set the branch to "main" and click "Save"

The site URL will be something like <https://roman-gardens.github.io/test-a/>  
Go ahead and test it out in your browser.  It may take a minute to be set up, and will initially just be the blank README.


## Set up deployment keys

We need to set up deployment keys so that the test site has permissions to be deployed from the main repo.  From a command line, you can generate a pair of keys with the following command:

```sh
ssh-keygen -t rsa -b 4096 -C "roman-gardens" -f mykeys -N ""
```

You should get 2 new files in your current directory:
- mykeys (private key)
- mykeys.pub (public key)

Add the private key to the source repo:
- Go to the source repo <https://github.com/roman-gardens/gre>
- Settings > Secrets > "New repository secret"
- Set the name to something like `ACTIONS_DEPLOY_KEY_TEST_B`
- Set the value to the contents of the `mykeys` file

Add the public key to the test repo:
- Go to the new test repo <https://github.com/roman-gardens/test-a>
- Settings > Deploy Key > Add deploy key
- Set the title to something like `ACTIONS_DEPLOY_KEY_TEST_B`
- Set the key to the contents of the `mykeys.pub` file

## Create a GitHub action

Next we'll create a GitHub action that can be used to deploy the test website:
- Go back to the source repo <https://github.com/roman-gardens/gre>
- Add a new file called something like `.github/workflows/publish-test-a.yml` that contains the following code, making sure to replace the 4 occurrences of "test-a" and "TEST_A" with whatever you called your new repo:

```yaml
name: publish to test-a website

on:
  workflow_dispatch:
    branches:
      - main  # Set a branch to deploy

jobs:
  build-deploy:
    runs-on: ubuntu-18.04
    steps:
      - uses: actions/checkout@v1

      - name: Setup Hugo
        uses: peaceiris/actions-hugo@v2
        with:
          hugo-version: 'latest'
          # extended: true

      - name: Build
        run: hugo --minify --baseURL "https://roman-gardens.github.io/test-a/"

      - name: Deploy
        uses: peaceiris/actions-gh-pages@v2
        env:
          ACTIONS_DEPLOY_KEY: ${{ secrets.ACTIONS_DEPLOY_KEY_TEST_A }}
          EXTERNAL_REPOSITORY: roman-gardens/test-a
          PUBLISH_BRANCH: main
          PUBLISH_DIR: ./docs
        with:
          emptyCommits: false
          commitMessage: ${{ github.event.head_commit.message }}

```

These steps have already been done for `test-a`, but they could be used again to create a secondary test site `test-b`, etc.


## Build the new test website

Now that we have done the hard part of setting everything thing up, it will be fairly easy to regenerate the test website whenever we want to preview a particular branch of the source repo:

* Go to the source repo <https://github.com/roman-gardens/gre>
* Go to the "Actions" tab
* On the left, click on our new workflow called "publish to test-a"
* On the right, click the "Run workflow" button and select the branch we would like to use

It usually takes 3-5 minutes for the process to run, using Hugo to generate the website files.  The page will automatically update when the process is complete.  After it finishes, it still might take a few more minutes for GitHub to build the actual website from the website files.  So the entire process may take 10 minutes or more.

Check the new test website at <https://roman-gardens.github.io/test-a/> and be sure to do a hard-reload in your browser (CTRL-SHIFT-R) to force it to fetch all the latest files.