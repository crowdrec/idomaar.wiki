### Idomaar prerequisites
Install Vagrant from [https://www.vagrantup.com/] and VirtualBox from [https://www.virtualbox.org/].   
On linux system use the provided packages on "www.vagrantup.com" site, don't use the vagrant provided with standard repo.

On windows machine you should install git-shell or other bash environment in order to be able to run the ssh command. You can use the "git bash" shell from https://git-scm.com/download/win.   

The evaluation framework can be run both on local Vagrant installation or Amazon AWS, access the following pages for specific guides:   
https://github.com/crowdrec/idomaar/wiki/Getting-Started---VirtualBox

### Run a full example evaluation: Amazon AWS   
Prerequisites to run the Idomaar on aws:
- switch to "aws" branch with `git checkout aws`
- obtain your secret/access key (generate it from IAM console)
- create a .pem key for access your machine and make it accessible from your launching environment

You have the option of use the prebuilt images (AMI) publicly available on Oregon or to provision the instance starting from an Ubuntu image, default behaviour is to startup a basic Ubuntu image, if you want to start from a pre-built image (and speedup the process) use the following environment variable:   
AMI_PREBUILT=true

You can modify, if needed, KEYPAIR_NAME, REGION and INSTANCE_TYPE directly on Vagrantfile.
  

1. **Start the computing environment**   
 a simplified computing environment using 0MQ interface can be run with:   
`cd ROOTDIR/computingenvironments/01.linux/01.centos/01.mahout `   
`AMI_PREBUILT=true AWS_ACCESS_KEY_ID=<<YOUR ACCESS KEY>> AWS_SECRET_ACCESS_KEY=<<YOUR SECRET KEY>> AWS_PRIVATEKEY_PATH=~/PUBLICKEY.pem vagrant up --provider=aws`

Retrieve the IP of the created machines.  

2. **start the recommendation engine** on the computing environment:     
`AMI_PREBUILT=true AWS_ACCESS_KEY_ID=<<YOUR ACCESS KEY>> AWS_SECRET_ACCESS_KEY=<<YOUR SECRET KEY>> AWS_PRIVATEKEY_PATH=~/PUBLICKEY.pem  vagrant ssh -c 'sudo /vagrant/algorithms/01.example/itembasedrec.sh start'`   

3. **Execute the Orchestrator**
The template evaluation, with Mahout and MovieTweetings data,  can be executed with:   
`cd ROOTDIR/datastreammanager`    
`AMI_PREBUILT=true AWS_ACCESS_KEY_ID=<<YOUR ACCESS KEY>> AWS_SECRET_ACCESS_KEY=<<YOUR SECRET KEY>> AWS_PRIVATEKEY_PATH=~/PUBLICKEY.pem vagrant up --provider=aws`    
`cd ROOTDIR`     
`AMI_PREBUILT=true AWS_ACCESS_KEY_ID=<<YOUR ACCESS KEY>> AWS_SECRET_ACCESS_KEY=<<YOUR SECRET KEY>> AWS_PRIVATEKEY_PATH=~/PUBLICKEY.pem ./idomaar.sh --new-topic --comp-env-address tcp://<<COMPUTING_ENV_IP>>:2760 --training-uri https://raw.githubusercontent.com/crowdrec/datasets/master/01.MovieTweetings/datasets/snapshots_10K/evaluation/training/data.dat --test-uri https://raw.githubusercontent.com/crowdrec/datasets/master/01.MovieTweetings/datasets/snapshots_10K/evaluation/test/data.dat`   
Where COMPUTING_ENV_IP is the one retrieved at step 2.

4. **Evaluation result**   
At the end of the process you should be able to see the evaluation result like the following:   
`INFO     [datastream] Mode: recall@N`   
`INFO     [datastream] Number of total elements in the GT: ...`   
`...`   
`...`   
`INFO     [datastream] Mode: precision`   
`INFO     [datastream] Precision: ...`   
`INFO     [datastream] Mode: precision@N`   
`INFO     [datastream] Precision@1: ...`   
`...`   
`...`   


The generic command line command is:   
`./idomaar.sh --new-topic --comp-env-address tcp://0MQHOSTNAME:0MQPORT --training-uri TRAINING_URI --test-uri TEST_URI`   
 
--new-topic create the topic in Kafka orchestrator   
--comp-env-address is the hostname and port of the 0MQ instance of the computing environment   
--training-uri URI for training data in idomaar format   
--test-uri URI for test data in Idomaar format   

### Troubleshooting   
**Error "setting certificate verify locations:" on Ubuntu linux**
This error can be resolved with the following command:   
` sudo cp -s /etc/ssl/certs/ca-certificates.crt /etc/pki/tls/certs/ca-bundle.crt`   