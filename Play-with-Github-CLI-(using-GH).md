# Play with GitHub CLI (GH)

## Prerequisites

- GitHub CLI: version 1.3.1 (2021-09-30)
- Ruby 2.7.1
- Python 3

Some configuration details must be defined (in _configuration.rb), like:
1. `GITHUB_ORGANIZATION_NAME` to store the name of the organization
2. `REPOSITORIES_CLONE_LOCATION_PATH` location of the clone sif you want to make a dump of the organisation repositories
3. `REPOSITORIES_CLONE_URL_JSON_KEY` to choose the JSON key to get the repository URL from GitHub API

## Prepare project

```shell
brew install gh
```

## Third-party elements

This project uses [GitHub CLI](https://github.com/cli/cli), licensed under MIT license.

## Features

### Make a backup of organization repositories

_Keywords: #organisation #GitHub #repositories #clones #dump_

This feature allows to clone all repositories of the defined GitHub organization and save them in a specific folder.

Run the following command:
```shell
bash GitHubWizard.sh backup-all-repositories-from-org
```

This script will trigger the _gh_ client which may ask you to athenticate to the GitHub API.
Then the Shell script will pick configuration details from the Ruby configuration file; and triggers another Shell script for the data process. A Python code will be called too. Yep, I like scripting. And both Python, Ruby and Shell.
_So imagine a python eating ruby gems in a shell. Gorgeous isn't it?_

You need to define in the _configuration.rb_ files the Github organisation at **GITHUB_ORGANIZATION_NAME**.
You have to also define the location to store clones at **REPOSITORIES_CLONE_LOCATION_PATH**

**You should also have your _git_ environment ready, i.e. add your SSH private key if you clone by SSH for example.**