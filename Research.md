# Week 1

### What are Git and GitHub?

Git is a free distributed version control system that is installed locally. It enables developers to manage project's source code history. You can track your changes and revert to previous builts. Github however is a clous based platform that levarages git tools. It enables other developers to contribute to the project and creates a collaborative environment.

### _Basic Git CLI commands_

` git init ` creates a new local repository 

` git remote add origin "ssh repo url" ` adds the local git repo to github repository.

` git add .` stage all the changed files, ready for commit.

` git commit -m "Optional commit message" ` commit changes with a message.

` git status ` See the changed files.

` git push ` Push the local changes to Github

` git pull ` Pull the latest changes from the origin (Github) and merge locally.

` git checkout branchName ` Switch to a branch

` git checkout -b newBranchName ` create a new branch

` git branch ` monitor which branch you are currently at.

### Basic use of WikiData API

Wikidata is a part of a Wikimedia family and it's a sister project of Wikipedia. It's fair to say that it is Wikipedia of data.

` BASE_URL ` = ` https://en.wikipedia.org/api/rest_v1/ `

Sample Get Request 

` Get ` ` page/title/MAIN_PAGE `

``` yaml {
    "items": [
        {
            "title": "Main_page",
            "page_id": 217225,
            "rev": 777924062,
            "tid": "f8fc25f0-9e1c-11ec-9f5d-0d952702a81c",
            "namespace": 0,
            "user_id": 196446,
            "user_text": "BD2412",
            "timestamp": "2017-04-30T03:05:54Z",
            "comment": "/* top */Multi-step process to replace deprecated template. using [[Project:AWB|AWB]]",
            "tags": [],
            "restrictions": [],
            "page_language": "en",
            "redirect": true
        }
    ]
} `  

 