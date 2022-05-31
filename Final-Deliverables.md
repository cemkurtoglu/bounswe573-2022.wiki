


  # Swe573

  Software Development Practice

  Boun CoLearn Webapp 
***


**Developed by Cem Kurtoğlu**

**Date: 30.05.2022**

**Project name: Boun CoLearn**

**Git Tag Version: v0.9**

**Deployment URI: http://3.122.192.153:8000**

**Deployment URI: http://18.195.198.153:8000**

**Git repository: <https://github.com/cemkurtoglu/bounswe573-2022>**



# Table of Contents 

[HONOR CODE ](#honor-code)

[Overview ](#overview)

[Software Requirements Specification](#software-requirements-specification)

[Status of the project ](#status-of-the-project)

[Explanation and Testing ](#explanation-and-testing)

[Design ](#design)

[Database Design ](#database-design)

[Mockups and Images ](#mockups-and-images)

[General View of the mockup ](#general-view-of-the-mockup)

[Authentication ](#authentication)

[Home Page ](#home-page)

[Home tab ](#home-tab)

[Explore tab ](#explore-tab)

[Social Spaces tab ](#social-spaces-tab)

[Social Space ](#social-space)

[Social Space Topics ](#social-space-topics)

[Posts ](#posts)

[Creating post mechanism ](#creating-post-mechanism)

[Different Post Views ](#different-post-views)

[Blog post ](#blog-post)

[Profile Page ](#profile-page)

[Profile Settings Page ](#profile-settings-page)

[System Manual ](#system-manual)

[User Manual ](#user-manual)

[References ](#references)

# HONOR CODE

Related to the submission of all the project deliverables for the Swe573
2022 Spring semester project reported in this report, I Cem Kurtoğlu
declare that:

\- I am a student in the Software Engineering MS program at Bogazici
University and am registered for Swe573 course during the 2022 Spring
semester.

\- All the material that I am submitting related to my project
(including but not limited to the project repository, the final project
report, and supplementary documents)

have been exclusively prepared by myself.

\- I have prepared this material individually without the assistance of
anyone else with the exception of permitted peer assistance which I have
explicitly disclosed in this report.

Your Name

Cem Kurtoğlu

# Overview

For the class assignment we were required to develop a social media
Django web application that is concentrated on interactive learning and
collaboration. The main goal was to create a platform where all of the
users are both teachers and students, sharing their knowledge with the
community and learning from others within their network. The platform
has all the standard social media futures like following others, posting
different types of content such as questions, learning videos and blog
posts, like or dislike posts and authentication. It also has social
spaces where like-minded users can create or join to social spaces and
interact with others. The main idea behind social spaces is that, people
with common interests can gather in a social space and start sharing
their knowledge and expertise within that space.

Throughout this article, I will talk about what I did to develop a
learning-themed social media app.

# Software Requirements Specification[^1]

1.  First-time users should be able to create a profile with his/hers
    email and password.

2.  The system should ask for user credentials or display a "create an
    account" page, before giving access to the website's content to the
    users.

3.  The system should provide a tabular browser interface so that the
    user can create questions, videos, blogs and questionnaires in order
    to share it within the website.

4.  The user should be able to see other users\' posts through the
    explore page.

5.  The user should be able to see their friend\'s posts through his/her
    feeds page.

6.  The users should be able to follow other users.

7.  The user should be able to upvote or downvote a post.

8.  The user should be able to upvote or downvote a comment in the post.

9.  The user should be able to reward other users who contribute to
    his/hers post with badges by clicking the menu button on their
    comments.

10. While creating a post, the user should be able to attach tags that
    are related to the post.

11. While creating a post, the user should be able see the available
    tags that can be used in the website and choose a tag related to the
    post.

12. While creating a post, the user should be able to attach other users
    to his/hers post.

13. The system should allow users to comment/reply on comments.

14. The system should display interactions data in the user's profile
    page, such as the amount of upvotes received, the amount of
    downvotes received, the amount of questions answered, the amount of
    questions asked, the badges received and relevant information about
    each badge.

15. The user should be able to edit his/her profile through profile
    settings page.

16. The profile settings page should be accessible through a drop-down
    menu, which will be located at top right side of the screen.

17. The user should be able to edit his/her email address, address,
    name, last name, account credentials, hobbies and interests and
    profile picture from the profile settings page.

18. The user should be able create a custom learning space where they
    can follow a group of other users and only see relevant information
    that would be filtered based on the tags of the posts.

19. The custom learning spaces should be accessed through the home page.

# Status of the project

User Profile Page Completed

Profile Settings Page Completed

Following Friendship Feature Completed

Post Likes and Dislikes Completed

Main Page with Home, Explore and Social Space Tabs Completed

Video, Question and Blog Posting Feature Completed

Displaying Different Type of Posts Completed

Create or join social spaces Completed

Social Spaces page and social spaces posts Completed

Authentication Completed

Dockerization Not-completed

Deployment Not-completed

## Explanation and Testing

User profile page is displaying information from the database. It is
tested by changing values from the profile settings page and it is
displaying the correct information. The profile settings page consists
of a form. While doing manual testing it was accepting other fields that
the user model has so that the proper code in the forms.py file needed
to be updated for the functionality to work. Though on the main page
where the video, question and blog posting mechanism resides was
creating the same type of issue. I fixed that issue by implementing ajax
scripts for each form function. These scripts are working as a
"onClickListener" which I am more familiar of and it makes the buttons
listen to the click events instead of running each time a page is
refreshed. Once these scripts were implemented all the posting mechanism
started working smoothly. However, the uploaded content is not
controlled by the system, meaning that the system is enabling you to
upload any type of file even though your intention is to create a video
post. Following friendship feature is tested by logging in to different
accounts and following each other. Through the database I saw that I can
follow and unfollow users with no issues. Also, I looked at the user
profile page where you can see the number of followers and the number of
people that you are following. The numbers were changing how it supposed
to. Create and Join Spaces functionality is also working without any
flaws. Same type of manual testing has done to prove that the
functionality is completely working. I also followed and unfollowed
people before creating new spaces since on creating social space you can
only add the people that you are currently following. In social spaces
right side is for displaying the members posts. This was tested by
adding new members to the space. Their posts were showing once they were
added. The social spaces are not accessible by other users and I tried
to access the social spaces from the urls which I was seeing an error
page. Also the posting mechanism which makes the social spaces more
"engageable" is working flawless.

What is not working properly is the authentication page. It is not
displaying any error messages to the console however every time I tried
to create an account it was giving me "required field" error on the
create an account page. Even though I was filling each fields I am
receiving this message but if I try it for the second time even with
different information create an account page directs me to login page,
which is the normal behavior. The authentication doesn't have smtp
server and it doesn't send a confirmation mail. However, it is
communicating with database and it tells you proper error messages such
as invalid password, username already exists and such.

The main issue that I faced and couldn't solve is dockerization and
deployment. I dockerized my application and it is working if I use
127.0.0.1:8000 url. However, if I use localhost:8000 I am seeing the
page without styling. This is making the webapp not usable in any way in
production. I suspected that the root cause of the issue is related to
my nginx image. My dockerized application have 3 images; web, db and
nginx. When I docker-compose up the containers, the nginx server is not
accessing my static folder where all my bootstrap and other syling files
are residing. The application is deployed to AWS server in this state.
The public ip for this server is 3.122.192.153:8000.

I have tried another approach for deployment. Instead of using docker, I
created a RDS database and connected my database to my EC2 instance. The
process is manual since I created a virtual environment and ran the
server using the python command inside the virtual environment. I
installed git to the virtual machine and cloned my project. In
production the website is working with some flaws. Some of the static
files are not showing how it supposed to but the core functionality is
working. Also, I am receiving broken pipe error which, I believe, is
causing the server to shut down. This is the public ip
18.195.143.198:8000

# Design

## ![](vertopal_f86a35265c804db1972ef01395dc486c/media/image2.png){width="5.920833333333333in" height="4.8381944444444445in"}[^2]Database Design

This is the ER diagram of the final database. Here you can see the
relationship of different database tables.

-   user_profile_page_settings_user is the main user class of the
    application. It is inheriting from AbstractUser so that all the
    authentication related tables are connected to it. When you create
    an account and modify your account from the profile settings page,
    this table gets updated.

-   user_profile_page_settings_user_following table is for handling the
    following logic between users.

-   home_page_tags is holding the registered tags that can be used to
    make a post.

-   home_page_posts is holding all types of posts which are video,
    question and blog post.

-   home_page_postlikes and home_page_postdistlikes are for holding who
    liked or disliked which post information.

-   Social_space_socialspace is holding social spaces and
    social_space_socialspace_users are holding the registered members of
    the social spaces.

## Mockups and Images

### ![](vertopal_f86a35265c804db1972ef01395dc486c/media/image3.png){width="6.705555555555556in" height="5.584027777777778in"}[^3]General View of the mockup

## 

## ![](vertopal_f86a35265c804db1972ef01395dc486c/media/image4.png){width="2.428472222222222in" height="4.648611111111111in"}Authentication

![](vertopal_f86a35265c804db1972ef01395dc486c/media/image5.png){width="2.566666666666667in"
height="3.473611111111111in"}![](vertopal_f86a35265c804db1972ef01395dc486c/media/image6.png){width="4.833333333333333in"
height="3.501388888888889in"}This is the authentication page where the
user can either choose to login or create an account through the buttons
on the left side of the white box. If you look closely the selected
pages are highlighted with orange.

## Home Page

### ![](vertopal_f86a35265c804db1972ef01395dc486c/media/image7.png){width="5.381944444444445in" height="5.089583333333334in"}Home tab

![](vertopal_f86a35265c804db1972ef01395dc486c/media/image8.png){width="2.3875in"
height="5.122916666666667in"}This is the first page that you see once
you are logged in. At home page you can create posts and browse through
the tabs such as explore, home and social spaces. As you see the mockup
and actual design is very similar. The majority of the applications
capabilities are handled here which makes the application easy to use.
At top of the page you'll see a navigation bar. This bar exists on all
pages except authentication page. From this bar you can always navigate
to home page by clicking on the boun learn logo at the left, you can
click on the user profile image to go to your profile or click on the
dropdown menu to go to settings page or logout.

At top you see different post tabs that I will be talking later on.

Explore tab displays all the content in the website. Home tab displays
the posts of the people that you follow. Social Spaces tab displays the
social spaces that you are enrolled. From that tab you can create a SP
or register yourself to a SP.

At home tab you can only see the posts of the user that you are
following. In this case Suzan Uskudarli is following Tolga Albayrak and
that's why she is seeing his latest blog post.

### ![](vertopal_f86a35265c804db1972ef01395dc486c/media/image9.png){width="4.506944444444445in" height="5.560416666666667in"}Explore tab

![](vertopal_f86a35265c804db1972ef01395dc486c/media/image10.png){width="2.8958333333333335in"
height="5.686111111111111in"}

In this page you see every user's posts including your own. The
intention is to create an environment where the users can see different
types of content and if they like it they can browse through their
profile and follow them. However, this page is not tailored to every
person's interest. It is showing all the posts in the system.

### ![](vertopal_f86a35265c804db1972ef01395dc486c/media/image11.png){width="2.73125in" height="5.598611111111111in"}Social Spaces tab

![](vertopal_f86a35265c804db1972ef01395dc486c/media/image12.png){width="5.783333333333333in"
height="5.011805555555555in"}

In this tab the user can see the social learning spaces that he/she is
currently enrolled. Also he/she can create a space from scratch or find
an already created space by clicking on the new space button.

#### ![](vertopal_f86a35265c804db1972ef01395dc486c/media/image13.png){width="3.089583333333333in" height="5.480555555555555in"}New Space -- Create Space

![](vertopal_f86a35265c804db1972ef01395dc486c/media/image14.png){width="3.629166666666667in"
height="4.397222222222222in"}![](vertopal_f86a35265c804db1972ef01395dc486c/media/image15.png){width="2.71875in"
height="4.490972222222222in"}

In social spaces tab you can create or register to social spaces. The
picture on the left is a pop window for selecting the already created
social spaces. The picture in the middle is a pop up window for creating
a social space. You can select the image of the social network along
with people who you want to engage with within that social space. You
can only select the people that you are following.

## Social Space

![](vertopal_f86a35265c804db1972ef01395dc486c/media/image16.png){width="5.430555555555555in"
height="5.972029746281715in"}

This is the main page for social spaces. On the right side you are
seeing the posts of the people who are registered to this social space.
The creator of the social space is registered automatically once he/she
creates the social space. In this picture we are seeing Suzan
Uskudarlı's account. She created the social space and added others such
as Tolga Albayrak to this space. On the right side we are seeing the
main topics of this space. Currently we only have General, Community and
Collaborative Learning topics. The enrolled social space users can go
these topics, share their questions/recommendations and interact with
other members.

### Social Space Topics

![](vertopal_f86a35265c804db1972ef01395dc486c/media/image17.png){width="5.970710848643919in"
height="5.823611111111111in"}

This is the topics page of the social spaces. This is where social space
members interact one and other related to the context of the social
space. As mentioned previously the current status of the application is
only allowing you to create posts in General, Community and
Collaborative Learning topics. In this example Suzan Uskudarlı is asking
a question about the post that she saw in the learning space and the
post owner writes back to her question in the collaborative learning
topic. These posts and the entire social space can only be accessed by
the members of the social space community. The rest of the users of this
website don't have an access to these spaces without registering.

## Posts

### Creating post mechanism

![](vertopal_f86a35265c804db1972ef01395dc486c/media/image18.png){width="5.722916666666666in"
height="5.4944444444444445in"}

There are 4 types of posts. These are video, question, blog and
questionnaire. Each post has different tabular views for posting. At the
next page you'll see the actual finished pages of different posting
mechanism views. However, the questionnaire post mechanism is not
implemented yet.

![](vertopal_f86a35265c804db1972ef01395dc486c/media/image19.png){width="6.432692475940508in"
height="2.4461318897637794in"}![](vertopal_f86a35265c804db1972ef01395dc486c/media/image20.png){width="6.489869860017498in"
height="1.8942300962379703in"}![](vertopal_f86a35265c804db1972ef01395dc486c/media/image21.png){width="4.876388888888889in"
height="6.295833333333333in"}![](vertopal_f86a35265c804db1972ef01395dc486c/media/image22.png){width="3.2527471566054245in"
height="1.7788462379702537in"}

### ![](vertopal_f86a35265c804db1972ef01395dc486c/media/image23.png){width="4.518055555555556in" height="1.7013888888888888in"}Different Post Views

![](vertopal_f86a35265c804db1972ef01395dc486c/media/image24.png){width="3.73623687664042in"
height="3.9400634295713037in"}![](vertopal_f86a35265c804db1972ef01395dc486c/media/image25.png){width="2.7375in"
height="3.533333333333333in"}These are the 3 different post types. The
pictures on the left is showing question post, blog post and a video
post. Once the post is created by the user these posts are displayed in
either home tab or explore tab in this fashion. These posts can also be
seen in the profile page. Each post has like and dislike buttons on the
left corner. At the right corner there are two buttons. These buttons
are for sharing the post and see the nested commenting. However these
functionalities are not implemented yet.

### Blog post

![](vertopal_f86a35265c804db1972ef01395dc486c/media/image26.png){width="9.72638888888889in"
height="4.719444444444444in"}This is the blog post page. If you like the
post and want to go on and read more about it you can click on the blog
post button that is highlighted in orange and you'll be directed to this
page. On top you'll see the associated tag to this post, the title of
the post, the author and the image. The below part is the blog content.

## Profile Page

![](vertopal_f86a35265c804db1972ef01395dc486c/media/image27.png){width="6.047916666666667in"
height="5.6715277777777775in"}

This is the view of the profile page. This page is accessible through
the navbar. If you click on your name on the top right side, you'll be
directed to your profile page. Here you can see the information that you
are sharing with everyone in this website. The left side is showing your
about me, birthdate, email address, country of residency, and marital
status. At the bottom of your profile picture your name, your occupation
and your following/followers information are being displayed. In the
middle you are seeing the posts that you have created. The Stats part on
the right side is not finished yet but the it will display the total
like, total comments and total shares.

![](vertopal_f86a35265c804db1972ef01395dc486c/media/image28.png){width="5.752083333333333in"
height="5.968055555555556in"}This is the view when you click on other
peoples names. You get access to see their profile pages and you can
follow or unfollow them by clicking a button under their name.

## ![](vertopal_f86a35265c804db1972ef01395dc486c/media/image29.png){width="9.72638888888889in" height="4.9319444444444445in"}Profile Settings Page

This is the profile settings page where you can update your personal
information along with change background and profile pictures.

# System Manual

The application is not dockerized properly so the best way is to create
a database locally and connect the application. However, you can install
docker compose to your local machine along with the docker app and ran
docker-compose up.

Inside the project folder you can create a virtual environment using the
command:

python3 -m venv virtualenv/env

Then you need to run the command below to activate and enter the virtual
environment.

source env/bin/activate

Once you are inside your virtual environment you should start installing
the requirements using this command:

pip install -r requirements.txt

Once the installation is complete you should update your settings.py
files database part with your db settings. Below is my current local
machine settings.

![](vertopal_f86a35265c804db1972ef01395dc486c/media/image30.png){width="4.665399168853893in"
height="2.2961625109361328in"}

Once there is a DB up and running, then we can make the migrations for
each application

python3 manage.py makemigrations user_profile_page_settings

python3 manage.py makemigrations home_page

python3 manage.py makemigrations social_space

And after migrations we migrate the changes

python3 manage.py migrate

After the migration is complete the application can run using

python3 manage.py runserver

# User Manual

As I have explained in detail the functionality of the application in
the mockups section of this paper, the user can go in and create an
account or log in using his/her credentials. Then he/she will be
directed to the main page where he/she will see the posting mechanism
and different tabs. These tabs are explore tab which displays every
content in the website, home tab which displays the followed users
content and social spaces tab which displays join/create buttons along
with the registered social spaces. The user can create posts in the main
page. Browse through the different content in the explore tab and access
to peoples accounts by clicking on their profile names. Through their
profile pages, the user can follow/unfollow other users. In the main
page from the social spaces tab the user can join an already created
social space or create a new social space from the people who he/she is
following. Once in the social space all of the members posts are
displayed on the right and based on these contents the participants of
this space can post their questions in the topic pages that are located
at the left side of the social space page.

# References

In this project I used a prebuilt html template from Crumina below you
can access to the template.

<https://themeforest.net/item/olympus-html-social-network-toolkit/19755363>

[^1]: <https://github.com/cemkurtoglu/bounswe573-2022/wiki/Deliverables#functional-requirements>

[^2]: <https://github.com/cemkurtoglu/bounswe573-2022/wiki/Deliverables#final-database-er-diagram>

[^3]: <https://github.com/cemkurtoglu/bounswe573-2022/wiki/Deliverables#co-learning-website-mockup>
