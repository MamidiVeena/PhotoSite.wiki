This project is the implementation of MVC Architectural Pattern. Photosite is a Web Application where users can share their photos and can comment on them.


### Introduction:

Application is developed using Ruby on Rails, HTML5 and SQLite database.Application has information about the users like First name, Last name and provides the picture and comments for each user. This project uses the modules for migrating the database using SQLite and Controllers for Web Application in Ruby on Rails. The application is about having photos of different users with the comments and responses for each photo. 
Data is retrieved using SQLite and it is preloaded.
Application is deployed on to Amazon EC2 Instance.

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

### Special ISSUE 1: What happens when an instance stops running?

We can create image of the instance, which is similar to a snapshot, it saves the current instance as is. It is stored under AMI section of the AWS service section.
COST:
There is no cost to make an AMI itself, but if you're making it from a running instance you will pay the fees for running a micro instance (which is about $0.02/hr, depending on availability region - see the pricing details) and also fees for using the EBS root for however long you use it. When storing the AMI, you only pay for the S3 storage taken from the snapshot. The root FS must be an EBS volume (for all micro instances), but this is stored as an EBS snapshot (which are stored in S3, rather than EBS) so you pay S3 fees to store it. Note that EBS charges per allocated GB, while S3 charges per used GB; with the way they do things, a 10G EBS volume that only has 500MB on it will only take up approx. 500MB of S3 storage.


### Special ISSUE 2: what happens when you reboot an instance and what can you do?

Everytime when an instance is restarted or rebooted in AWS, it's public IPV4 address changes. And the public IPV4 address URL which we used to accesss before, no longer works. To face this issue, we can use Elastic IP offered by AWS. We can create an elastic IP for any instance and it helps us from this problem.

COST: Elastic IPs are totally free, as long as they are being used by an instance. However, Amazon will charge you $0.01/hr for each EIP that you reserve and do not use. You will be charged if you ever remap an EIP more than 100 times in a month.

### Docker implementation:

-> First create a docker hub account and a repository
-> Define Dockerfile and docker-compose.yml in the Rails project.
-> Login to docker through command prompt using : docker login
-> Build docker image using : docker build -t XXX .
-> Check for the image built using: docker image ls
-> Followed by : docker compose up
-> To push the image we should use 2 commands:
	docker tag _imageID_ name/rep:latest  (name/rep from docker hub)
	docker push name/rep

### AWS implementation:

-> Launch AWS EC2 instance
-> Preserve the private key .pem file
-> Open puttygen and load the key(.pem), to generate a .ppk file for logging into the server through putty
-> Open putty - give public IPV address as hostname and give .ppk file in connection->ssh->auth on the left panel
-> Login as: ubuntu
-> sudo snap install docker
-> docker run -d -p 3000:3000 name/rep:latest
-> docker pull name/rep


Post logging into the server, use this command:
rails server -b http://(public IPV4 address) -p 3000

### Youtube URL (Working Video): 
https://youtu.be/u6qjA9-yPcc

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

### Screenshots
[Project Screenshots( AWS and Docker)](https://drive.google.com/drive/folders/1YnKs16M0sPCCzd5baAX0Nwep2IXKuz-v?usp=sharing)
