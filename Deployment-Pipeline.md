### Project Setup
* Setup Development Tools
* Create AWS Account
* Turn On AWS CloudTrail
* Turn On Programmatic Billing
* Create IAM Users and Groups
* Add MFA for all relevant IAM Users
* Setup (or get access to) Version Control System
* Ensure Admin access to AWS account for Infrastructure Developers
* Ensure minimum of AWS Business Support Plan
* Setup cost monitoring tools 
* Install and configure a fully coded Continuous Integration (CI) server on AWS
* Illustrate Architecture diagrams for: Developer-Centric, Full Infrastructure Stack, Full Software System stack (minus Infrastructure)
* Publish Instructions for configuring CI platform
* Ensure a single-command script to run the infrastructure tests for the creation of environment(s)
* Setup Infrastructure Development Tools on local environment (e.g. laptop)
* Publish instructions for setting up infrastructure development tools
* Install and configure a fully coded Continuous Integration (CI) server on AWS
* Single-command script for launching the CI environment
* Single-command script to run the infrastructure tests for the CI server installation and configuration

### Commit Stage
* **trigger** - Polls multiple version-control repositories (infrastructure, application code, etc.) and logs the commit hash across the repositories for use in building various system resources as part of the deployment pipeline.  
* **build** - Compile source code
* **package** - Creates a software distribution
* **store_packages** - Store the software into a repository for later use
* *unit_tests* - Run fast-running tests that don’t require access to heavyweight resources such as file systems and databases
* *static_analysis* - Run coding standards, coverage, security, duplicate, cyclomatic complexity and other fast-running static code analysis tools. Some teams incorporate thresholds into this stage to fail the build for systems that don’t meet company standards. 

### Acceptance Stage
* **build_environments** - run infrastructure automation code to install/configure operating systems, application/web servers, etc. 
* **configure_networking** - run infrastructure automation code to install/configure Virtual Private Cloud (VPC) and other networking resources
* **configure_database** - run infrastructure automation code to install/configure database server(s)
* *scripted_database* - run database code to establish a small database and dataset capable of running through all longer-running tests
* **deploy_software** - deploy the software packages (from the commit stage)
* *integration_tests* - run automated tests that verify behavior with heavyweight resources such as database and file servers
* *deploy_monitoring*- Apply monitoring to environment
* *acceptance_testing* - run automated specification tests that don’t require a GUI
* *functional_tests* - If necessary, run automated functional tests against a GUI (these tests are often brittle)
* **infrastructure_tests** - If necessary, run automated infrastructure/deployment tests
* *system_testing* - run end-to-end automated tests across the entire system and across systems
* *create_images* - Create Amazon Machine Images (AMIs) of the environments create in this stage.
* *publish_artifacts* - Publish all system artifacts to a binary repository manager
* *generate_documentation* - Generate all system documentation. This may include diagrams based on committed code, code documentation, etc.
* **auto_terminate_environment_acceptance** - Once the image is created in the create_images step, all environment resources are terminated.

### Capacity Stage
* *launch_environment_capacity* - Automatically launches environment based on AMI(s) generated in the Acceptance Stage.
* *load_production_like_database* - Load a database (from versioned code) on scale and similarity to production
* *load_performance_tests* - Run automated load and performance tests against the application and environment
* *chaos_tests* - Apply chaos and other stress tests against an environment
* *dynamic_security_analysis* - Apply automated dynamic security analysis 
*auto_terminate_environment_capacity* - Automatically terminate environment

### Exploratory Stage
* *approve_reject* - During the Exploratory Stage various stakeholders may be required to run through some verification before promoting to the next stage. Using a self-service deployment based on the image generated during the Acceptance Stage, each required stakeholder can verify system behavior. Once completed, each stakeholder will go to the CI system and click a button to Approve promotion to the next stage. Once all approvals are submitted, the pipeline automatically goes to the next stage. 

### Pre-Production Stage
* **launch_environment_preprod** -  Automatically launches environment based on AMI(s) generated in the Acceptance Stage.
* **load_production_database** - Load a database with data from production. Ensure data is in synch with the production database
* *database_update* - Apply database updates - both in structure and data via versioned data scripts
* *blue_green_deployment* - Using Route 53, Elasticache, ELB, Auto Scaling and databases to switch loads between blue/green environments (production and pre-production)
* **auto_terminate_environment_preprod** - After blue/green switch and after manual verification, terminate pre-production environment

### Production Stage
* **switch_dns** - Using Route 53 (or other DNS), switch the workload endpoint
* **publish_to_repo** - Publish any artifacts to repository manager

### Self-Service Application
* **launch_environment_self_service** - Launch environment based on the AMI created during the Acceptance Stage.

### Cross-Cutting (Supports all Stages)
* **aws_setup** - Setup AWS account
* **iam_setup** - Setup Identity and Access Management resources
* **dependency_management** - Establish binary repository manager and processes
* **logging_aggregation** - Push and monitor logs from multiple sources (e.g. AWS, Servers, Operating Systems, Databases, etc.) into a single secure, searchable location
* **application_monitoring** - Monitor application
* **system_monitoring** - Monitor systems
* **cost_monitoring** - monitor all AWS resource costs
* **janitor** - Cleanup any AWS resources that have exceeded team thresholds
* **governance** - Flag resources that violate team standards
* **cd_scorecard** - Incorporates automated checks from AWS Trusted Advisor along with automated Cloud Delivery checks to present an overall release score
* **instructions** for maintaining and extending the deployment pipeline
* **diagrams** architecture diagrams for all infrastructure views (CI, Environments, Local, etc.)

