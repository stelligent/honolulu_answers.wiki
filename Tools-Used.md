### AWS Services Used
#### OpsWorks

[AWS OpsWorks](https://aws.amazon.com/opsworks/) is an application management service that let's you model your application infrastructure. It manages the provisioning of [EC2](https://aws.amazon.com/ec2/) instances, integrates with [VPC](https://aws.amazon.com/vpc/), [ELB](https://aws.amazon.com/elasticloadbalancing/) and [Elastic IP](http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/elastic-ip-addresses-eip.html) and provides [Auto Healing](http://docs.aws.amazon.com/opsworks/latest/userguide/workinginstances-autohealing.html) and [Monitoring](http://docs.aws.amazon.com/opsworks/latest/userguide/monitoring.html). OpsWorks can be configured to make calls to your [Chef](https://wiki.opscode.com/display/chef/Home) cookbooks for configuring servers, run deployments, etc.

#### RDS
[Amazon's Relational Database Service (RDS)](https://aws.amazon.com/rds/) takes care of all the DB administration, and let's you just work with the data store. We spun up a PostgreSQL RDS instance, and then configure it to work with the [Honolulu Answers Application](http://appdemo.stelligent.com/).

#### CloudFormation
[AWS CloudFormation](https://aws.amazon.com/cloudformation/) is a service for defining your AWS infrastructure requirements in an executable [JSON](http://json.org/) file. AWS CloudFormation gives developers and systems administrators an easy way to create and manage a collection of related AWS resources, provisioning and updating them in an orderly and predictable fashion.

### Other Tools Used
#### Jenkins

[Jenkins](http://jenkins-ci.org/) is a Continuous Integration server that runs all of the automation code we've written. 

Stelligent's CI server is running at [pipelinedemo.stelligent.com](http://pipelinedemo.stelligent.com/). It polls multiple Github repos for changes. When a change is discovered, it initiates the pipeline. If the pipeline is successful, it creates an OpsWorks stack. We run ```bluegreen``` job in Jenkins to set the IP Address of the OpsWorks stack instance and point the appdemo.stelligent.com subdomain. This automation uses [Amazon Route 53](https://aws.amazon.com/route53/).

The instructions detailing how to run your own Jenkins server and pipeline are located here: [honolulu_jenkins_cookbooks](https://github.com/stelligent/honolulu_jenkins_cookbooks).

#### Cucumber

[Cucumber](http://cukes.info/) is a tool for running automated tests written in a human readable feature format. 