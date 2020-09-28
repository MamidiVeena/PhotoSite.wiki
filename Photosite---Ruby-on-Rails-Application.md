This project is the implementation of MVC Architectural Pattern. Photosite is a web Application where users can share their photos and other users can comment.
Data is retrieved using SQLite and it is preloaded.
Application is deployed on to Amazon EC2 Instance.
Application is developed using Ruby on Rails, HTML5 and SQLite database.

### Introduction:

PhotoSite is a photo Sharing web application used to give information about the user like First name, Last name and provides the picture and comments for each user. This project uses the modules for migrating the database using SQLite and Controllers for Web Application in Ruby on Rails. The application is about having photos of different users with the comments and responses for each photo. 

### Implementation:
Implemented 3 main models and linked them with database tables.

User - has_many: photos, comments

Photo - has_many: comments, belongs_to: user

Comment - belongs_to: user, photo.

The route is based on User_id: example: user/3.


### Database part: Preloaded the data into database and fetched accordingly from their respective tables. 

Implemented features using the 2 URLS specified in the requirement. In this project, 2 working URLs are implemented as follows.

/user/index
The above URL displays all the users from the photosite database in a table format with their first and last name. First name of each user is a link (second URL is hit), on clicking it, redirects to their respective photos page where their photos, comments on them and date created are displayed. I am passing user id as the parameter to the below second URL.

/photos/index/id
This URL is referenced in first name of the user in /users/index page. On clicking the link, the user id of the user is retrieved and mapping is done accordingly to the photos and comments tables to display all the photos belonging to that user. Also, the creation date of the photo and who all commented on it and when, finally text of the comment are displayed. We have a link on name of the user who commented on a photo, by clicking that again routes to that user’s photos page.

### RUBY VERSION: 2.7.1

### Working URL s:

http://35.154.246.160:3000/user/index
http://35.154.246.160:3000/photo/index/1
http://35.154.246.160:3000/photo/index/2
http://35.154.246.160:3000/photo/index/3
http://35.154.246.160:3000/photo/index/4
http://35.154.246.160:3000/photo/index/5
http://35.154.246.160:3000/photo/index/6

### GitHub code URL:
https://github.com/MamidiVeena/PhotoSite

### S3 bucket URL having the user images:
https://s3.console.aws.amazon.com/s3/buckets/userimages-project-aws/?region=ap-south-1&tab=overview

### Docker URL for image:
https://hub.docker.com/repository/docker/mamidiveena/photosite

The below given google drive link consists of screenshots of AWS, docker, github and EC2 instance creation and execution. It also consists of the working URL screenshots.
[Project Screenshots( AWS and Docker)](https://drive.google.com/drive/folders/1YnKs16M0sPCCzd5baAX0Nwep2IXKuz-v?usp=sharing)
