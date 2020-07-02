Curseforge has some documentation on this, but a few steps are not covered. Use the following information to upload and submit a new addon or update an addon to Curseforge to display in Twitch. This content will be updated with the Overwolf move.

## First Time Configuration

You should be logged into your Curseforge/WoWAce account and in a project. You only need to do this one time.

1. When creating an addon, add the code to Github. During submission, select Github and add in the repo link. 
2. Generate an API token in Curseforge on [this page](https://authors.curseforge.com/account/api-tokens). Give it a name like GitHub and generate. Copy this token/keep the page open.
3. Open your GitHub repo, click **Settings** (not for your account, but for the repo).
4. Click **Webhooks**. Add a token. For the payload, add: https://www.curseforge.com/api/projects/{projectID}/package?token={token}

     Replace {projectID} with the numeric ID from the About This Project section of your project’s Overview page on CurseForge.
     Replace {token} with the token you just generated in #2. 
     Leave all other settings at their defaults.
5. Verify you get a pass, 200, for the webhook. That means GitHub and Curseforge are communicating. Life is good.

You can check your webhook anytime after creating a release to make sure it arrived to Curseforge. If it shows a yield sign, click the entry to check the latest push. If you see a timeout, just click Redeliver.

For info see [Automated Packaging](https://authors.curseforge.com/knowledge-base/projects/3451-automatic-packaging).

## Packaging Your Addon

For the easiest method of packaging a release, let Curseforge do the work for you! You only need to do this one time:

1. Add a file to your GitHub repo root called `.pkgmeta`. Don't add a name before the period. It is only used to create the addon.
2. In the file, add at a minimum: `package-as: HandyNotes_WarcraftConquest` This is the name of the addon and used for the zip file. You can add a ton more info as needed including dependencies (makes sure this addon is installed when installing this one). See [example](https://github.com/lorikrell/hn-wconquest/blob/main/.pkgmeta) for this addon.
3. Save to the repo.

When you create a Release, this file kicks off the addon packaging.

## Creating a Release

You will do this everytime you provide a new version of your addon:

1. Go to your GitHub repo releases. Example: https://github.com/lorikrell/hn-wconquest/releases
2. Click **Draft a New Release**.
3. Enter a tag, this is important! You should use a release numbering sequence like v1.0, v1.1, etc. 
4. Select the branch, master/main, etc.
5. For Release title, add the name of the release. Could just be the tag again.
6. Enter a changelog, stuff you added/changed.
7. Click **Publish Release**.

This kicks off a Curseforge build. Go to Curseforge!

1. Open your project on Curseforge. 
2. Click **File**. Click the link to the latest release file, make sure it is the version you set up for the release in GitHub.
3. Click **Edit**. 
4. Make any changes and edits. Make sure to edit the **Supported WoW Versions**! This is important! 
5. Click **Update File**.

It will go through an approval process. If approved, the file should display on the Twitch app and Curseforge, ready for the world!

