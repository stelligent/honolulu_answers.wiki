Welcome to the honolulu_answers wiki!

Creating the Honolulu stack with Cloudformation

## Setting up the Honolulu Answers application
1. Create a new [AWS IAM user](https://console.aws.amazon.com/iam/) and download the access keys. This user should have Aministrator permissions.
2. Launch an Ubuntu 12.04 [EC2](https://console.aws.amazon.com/ec2) instance in AWS
3. SSH into the Ubuntu 12.04 EC2 instance by clicking the checkbox next to the instance in the EC2 console, clicking the **Connect** button and following the instructions. 
4. Export your AWS Access Keys from the AWS IAM user you created in step #1:
```
export AWS_ACCESS_KEY_ID=YOURACCESSKEY
export AWS_SECRET_ACCESS_KEY=YOURSECRETKEY
```

Here's an ***example*** of what your exports might look like. Notice that your account number should *not* have hyphens or spaces:

```
export AWS_ACCESS_KEY_ID=AKIAJ3SRLadsdasdLUNHQ
export AWS_SECRET_ACCESS_KEY=uMPEOmaZ+niixOYjjdP6afasfawfasfsQbsqSup0rb2L+Y
```
Then, run the commands listed below:

```
sudo apt-get -y update
sudo apt-get -y install git postgresql ruby1.9.1-full ruby-bundler rubygems1.9.1 libxslt1-dev libxml2-dev libsasl2-dev libpq-dev sqlite3 memcached build-essential libsqlite3-dev libhunspell-1.3-0 gettext
\curl -sSL https://get.rvm.io | bash
source /home/ubuntu/.rvm/scripts/rvm
rvm install ruby-1.9.3-p484
git clone https://github.com/stelligent/honolulu_answers.git
cd honolulu_answers
bundle install
infrastructure/build_infrastructure_cloudformation.sh
```

# Configuring for VPC

* After creating a instance capable of running the AWS CLU and Ruby, run this command:  
```git clone https://github.com/stelligent/honolulu_jenkins_cookbooks.git```  
```cd honolulu_jenkins_cookbooks```  
```ruby create_vpc_and_jenkins.rb --help```  

# Installation instructions

* [Ubuntu 12.04](https://github.com/codeforamerica/honolulu_answers/wiki/Installation-Instructions-for-Ubuntu-12.04-Precise)
* [Mac OS X 10.8 Mountain Lion](https://github.com/codeforamerica/honolulu_answers/wiki/Installation-Instructions-for-OS-X-10.8-Mountain-Lion)