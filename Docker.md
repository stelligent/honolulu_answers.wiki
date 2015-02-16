[IN DEVELOPMENT]

The Honolulu Answers pipeline utilizes docker for building containers in which the Honolulu Answers application runs.

**Docker setup job**
When the docker setup job runs, it rebuilds the standard honolulu answers docker image and pushes it to your docker repository.

**Commit Job**
When the Commit Job is run, it does a docker run where it grabs the latest honolulu answers docker image from your docker repository and runs the honolulu answers unit tests. 


**Launch Dev Environment**
When the Launch Dev Environment job is run, it does a docker run where it grabs the latest honolulu answers docker image from your docker repository and launches it up on an EC2 instance for QA/Dev testing.




Docker setup job steps (Currently Manual):

1. Create EC2 instance in EC2 classic
2. SSH into Ec2 Instance
3. Follow commands:

`sudo -i`

`yum -y install git docker`

`service docker start`

`git clone https://github.com/stelligent/honolulu_answers.git`

`cd honolulu_answers`

`git checkout docker`

`cd pipeline/docker/`

`docker build -t honolulu_answers/image .`

`docker run -t -i honolulu_answers/image /bin/bash`



