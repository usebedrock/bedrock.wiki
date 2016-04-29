## Setting up a new bedrock project

There are 2 ways to set up a new bedrock project.

### Cloning

1. Clone `git@github.com:mono-company/bedrock.git`
2. Remove the remotes so you don't accidentally push to the original Bedrock repo: `git remote remove origin`

### Direct download

1. Download https://github.com/mono-company/bedrock/archive/master.zip
2. Rename the folder to `your-project-name` and set up a git repository for your project

## Upgrading a bedrock project

The best way to upgrade a bedrock project is to install the bedrock-cli tool. See https://github.com/mono-company/bedrock-cli . Then, you can run `bedrock upgrade` to upgrade your install to the latest version.