Before we write one line of code _(1)_, we do the following: 
* Write the Case Study (Challenge, Solution, Benefits) for the solution we're developing - as we expect it to be written at the conclusion of our work
* Write the initial FAQ (up to 15 or so Q/A) for the solution
* Write the README as we expect the system to be used
* Provide a Lightweight UI, strawman or mockups of the solution. This may be CD/Jenkins/Go screenshots, etc. 
* Illustrate the initial Infrastructure Architecture Diagram
* Write a _framework_ for the User Manual
* Write a _framework_ for the "non step def" Acceptance Tests (e.g. in Cucumber)

We apply a [five-step heuristic](https://www.linkedin.com/today/post/article/20140403151335-2129380-a-continuous-delivery-reference-implementation-on-amazon-web-services) to all of work as described in the *Five Steps to Continuous* section of [this article](https://www.linkedin.com/today/post/article/20140403151335-2129380-a-continuous-delivery-reference-implementation-on-amazon-web-services).

When we state that we have a "fully working CD system and software system in AWS", it means the following:

**Step 1 - New AWS Account**  
We should assume that it's starting from the point of creating a [new AWS account](https://aws.amazon.com/account/) (whether it is a new account or not, the CD system should be capable of running on a new AWS account).

**Step 2: Given the following resources**  
* Instructions (e.g. Github README, GDrive, Wiki, etc.)
  * Instructions for recreating complete software system are fully described in a step-by-step manner so that any technical professional can follow them. While comprehensive, the instructions should be no more than three printed pages.
* Version-Control Repositories (e.g. Github)
  * All application code, configuration, infrastructure code, data and automated tests to recreate the complete software system is contained in these repos. Moreover, all system code (i.e. the code/configuration to build CI server, etc.) is in version control as well.
* S3 
  * Location and name of the required S3 buckets and contents (i.e. if they're not present, the system won’t work) are clearly described in the README along with how to transfer contents between AWS accounts (as applicable)
* Binary Repositories
  * JARs/DLLs, etc. (Commons, etc.)
  * If applicable, these may be hosted in a Nexus, Artifactory, S3, etc. repo
  * Binary packages (For example, gems, yum, apt-get repos: Apache, MySQL, Tomcat, etc. packages)
  * Any external dependencies are clearly described in the README

**Step 3: Launch the CI/CD Platform (e.g. Jenkins)**
* Operator gets the version-controlled source code
* Operator configures the “External Configuration”: The documentation describes how to enter basic configuration data into a very limited number of configuration datasources (should not take more than 5 minutes to enter one time). For example, application repo URLs, credentials, etc. Moreover, the README describes how the Operator can modify this configuration data on an ongoing basis, as appropriate.
* Operator runs a single command to launch a fully-configured Jenkins stack in any [well-supported AWS region](https://aws.amazon.com/about-aws/globalinfrastructure/regional-product-services/) where all the AWS products being used in the stack are available
* Feedback mechanisms have been configured so that the right people are notified on the pipeline status after each commit. The feedback setup configuration is part of the External Configuration.

**Step 4: Working System**  
When code is committed to the version-control repositories, the fully configured deployment pipeline _(2)_ creates the full software system (application, configuration, infrastructure and data) until it’s ready to release to production or reports a failure. Failures are specified in automated tests that are committed to the version-control repo and run as part of the pipeline. From Stelligent’s perspective, we have more control over the infrastructure tests than other types of tests, so infrastructure should be operational whereas we might need to troubleshoot other parts of the software system to get application working.

**Ongoing**  
The CD system is run - even if no internal dependencies have changed - at least once a day (this is to verify that external dependencies haven’t broken the system). The CD system and infrastructure should adhere to Stelligent Information Security Policy. 

**Typical Deliverables**
* READMEs
* User Manual(s)
* CloudFormation scripts (JSON template)
* Orchestration scripts (in Ruby)
* CI configuration (XML and other files)
* Chef cookbooks/recipes (in Ruby)
* Cucumber tests
* Architecture Diagrams
* Training
* How-To Screencasts
* Policies and Patterns Documents
* Case Study

_(1)-Ideas borrowed from http://www.allthingsdistributed.com/2006/11/working_backwards.html_  
_(2)-For the purposes of Stelligent’s CD work, a [deployment pipeline](https://github.com/stelligent/honolulu_answers/wiki/Deployment-Pipeline) is a series of staged jobs linked together into an automated workflow. If any one the jobs fails, the whole pipeline fails. Typically, a pipeline is composed of Commit, Acceptance, Capacity, Exploratory, Pre-Production and Production Stages and assumes 24/7 system availability (i.e. a legit blue/green deployment)_