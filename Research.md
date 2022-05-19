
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

``` json 
{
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
} 
```

***

# Week 2

### What is Python and Django Framework?

Python is an object-oriented, high-level programming language that is commonly used for website development, task automation, data analysis, and data visualization. Django is a python based open-source web framework that follows the model-template-views architectural pattern.

### _Python Basics_

If statements

``` 
if age > 18:
    print("You are older than 18")
else:
    print(f'You are younger than 18, {age} is not allowed here')
```

```
if ageRestriction:
    print(f'Boolean worked: {ageRestriction}')
else:
    print('Boolean didnt work')
```

```
if name == "Nick":
    print(f'Name is: {name} and it is correct')
else:
    print('Something didnt work')
```

Functions

```
def hello():
    print("\nHello World")


hello() # calling a function
```

```
def helloWithParam(someString):
    print("Hello " + someString)

helloWithParam("Cem")
```

```
def helloWithParam1(name,age):
    print("Hello {}, you are {} years old".format(name,age))

helloWithParam1("Cem",20)
```
```
# setting parameters to a value if the function is called without any parameters

def helloWithParam2(name="John Doe", age=0):
    print("Hello {}, you are {} years old".format(name,age))

helloWithParam2()
helloWithParam2("Cemile",30)
helloWithParam2(30)
```

```
def returnParam(name="John Doe", age=0):
    return "Hello {}, you are {} years old".format(name,age)


returnString = returnParam()

print(returnString)
```

List

```
dognames = [ "fido", "Sean", "Sally", "Mark"]
print(dognames)
```
```
dognames.insert(0, "karabas") # instert to a specified index
```
```
dognames[1] # get the list item from the specified index
```
```
del(dognames[0]) # delete
```
```
len(dognames) # size of the list in integer
```
Loops

```
# Similar to for-each java

familyMembers = [ "Cem", "Mehmet", "Canan"]

for member in familyMembers:
    tempIndex = str(familyMembers.index(member))
    print(member + " index " + tempIndex)
```

```
# Similar to for i, i< size, i++

for x in range(0,10):
    print(x)
```

```
someValue = 10

while someValue < 18:
    print("current value is: " + str(someValue))
    someValue += 1
```
Dictionaries

```
# Similar to Map - Java

dictioanirieList = {"Ahmet":5, "Ayse":7, "Irmak":56}

print(dictioanirieList["Ahmet"])

dictioanirieList["Cem"] = 9 # add a new item

print(dictioanirieList)
```

Classes

```
class Human:

    def __init__(self,humanName,humanAge): # Constructor
        self.humanName = humanName
        self.humanAge = humanAge

    def returnParams(self):
        return [self.humanName,self.humanAge]
```


### _Django Web Project Setup and Use_

```
virtualenv -p python3 . # in the directory folder

django_admin startproject "project name" # start a project

python3 manage.py runserver # run the webapp in localhost

python3 manage.py startapp "app name" # creates the app

python3 manage.py migrate # generates sql commands
python3 manage.py makemigrations # executes sql commands - use those after creating a model class

python3 manage.py createsuperuser # create an admin for database admin console
```


***


# Week 4

### Project Description and Concept

#### Concept

I will be developing a co-learning platform where people can join and share their skills in the form of blog posts, question posts and videos. The goal is to create interaction among other users in order to increase the quality of the content on the website so that users can have access to reliable information.

#### Description - Draft

I am envisioning a website that creates a collaborative environment for its users. Users can post questions and receive answers to their questions in the form of comments. Users' interaction with the system is going to be displayed in their profile pages so that other users are going to be able to go on to different user-profiles and make an assessment of how reliable their response is. The profile pages are going to display interactions data, personal descriptions, and information as well as collected badges. Badges are a rewarding mechanism that this website is going to use. Badges are going to be created by the users who are posting a question in order to attract more people to answer their questions. The question asker is going to be able to create custom logic for distributing the badges to others. Overall, the goal is to create an environment where people with proper knowledge and expertise answer the questions of information seekers in a reliable and trustworthy platform.



***

# Week 5

### Functional Requirements and mockup

#### Functional Requirements

1.	First time users should be able to create a profile with his/hers email and password.
2.	The system should ask for user credentials or display a “create an account” page, before giving access to the website’s content to the users.
3.	The system should provide a tabular browser interface so that the user can create questions, videos, blogs and questionnaires in order to share it within the website.
4.	The user should be able to see other users' posts through the explore page.
5.	The user should be able to see their friends posts through his/her feeds page.
6.	The users should be able to follow other users.
7.	The user should be able to upvote or downvote a post.
8.	The user should be able to upvote or downvote a comment in the post.
9.	The user should be able to reward other users who contribute to his/hers post with badges by clicking the menu button on their comments.
10.	While creating a post, the user should be able to attach tags that are related to the post.
11.	While creating a post, the user should be able see the available tags that can be used in the website and choose a tag related to the post.
12.	While creating a post, the user should be able to attach other users to his/hers post.
13.	The system should allow users to comment/reply on comments.
14.	The system should display interactions data in the user’s profile page, such as the amount of upvotes received, the amount of downvotes received, the amount of questions answered, the amount of questions asked, the badges received and relevant information about each badge.
15.	The user should be able to edit his/her profile through profile settings page.
16.	The profile settings page should be accessible through a drop down menu, which will be located at top right side of the screen.
17.	The user should be able to edit his/her email address, address, name, last name, account credentials, hobbies and interests and profile picture from the profile settings page.

#### Mockup

Please click the link:

https://miro.com/app/board/uXjVOBEsV-4=/?invite_link_id=853589760945

Picture of the mockup 

<img width="791" alt="Screen Shot 2022-03-29 at 17 25 00" src="https://user-images.githubusercontent.com/16313464/160634348-a59093e1-da5d-462e-9384-f38ad3fadbbd.png">

***

# Week 8

### Initial Database tables from models.py classes. 


<img width="937" alt="Screen Shot 2022-04-19 at 02 54 35" src="https://user-images.githubusercontent.com/16313464/164046637-ffda4dc5-fadb-44db-a7df-ddf903dc6040.png">


# Week 11

[Docker Tutorial in order to deploy my application](https://www.youtube.com/watch?v=pTFZFxd4hOI)


## Remove .DS_Store File from Git Repo


If you had already add .DS_Store files into a git repo, you have to delete it using command below:

` find . -name .DS_Store -print0 | xargs -0 git rm -f --ignore-unmatch`

Append a rule to .gitignore file

` echo .DS_Store >> .gitignore `

Update repo

` git commit -am "remove .DS_Store files" `

If you don't want to repeat it, it's possible to set this rule globally.

See what git is currently tracking

` git ls-files `

Remove the files and folders that are unnecessary by git to track

` git rm -r --cached path_to_your_folder/ `


