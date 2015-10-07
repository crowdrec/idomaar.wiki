### Idomaar prerequisites
Install Vagrant from [https://www.vagrantup.com/] and VirtualBox from [https://www.virtualbox.org/].   
On linux system use the provided packages on "www.vagrantup.com" site, don't use the vagrant provided with standard repo.


### Download and extract the latest version of Idomaar
Access https://github.com/crowdrec/idomaar/releases, download the package and unzip the content

### Run a full example evaluation
The first full execution can take up to 1 hour, depending on the internet connection speed.   
Assuming ROOTDIR is the directory where you unzipped the Idomaar package.

1. Start the computing environment, a simplified computing environment using 0MQ interface can be run with:   
`cd ROOTDIR/computingenvironments/01.linux/01.centos/01.mahout `   
`vagrant up`

2. Execute the Orchestrator 
The template evaluation, with Mahout and MovieTweetings data,  can be executed with:   
`exec ./idomaar.sh --new-topic --comp-env-address tcp://192.168.22.100:2760 --training-uri https://raw.githubusercontent.com/crowdrec/datasets/master/01.MovieTweetings/datasets/snapshots_10K/evaluation/training/data.dat --test-uri https://raw.githubusercontent.com/crowdrec/datasets/master/01.MovieTweetings/datasets/snapshots_10K/evaluation/test/data.dat $@`   

The generic command line command is:   
`./idomaar.sh --new-topic --comp-env-address tcp://0MQHOSTNAME:0MQPORT --training-uri TRAINING_URI --test-uri TEST_URI`   
 
--new-topic create the topic in Kafka orchestrator   
--comp-env-address is the hostname and port of the 0MQ instance of the computing environment   
--training-uri URI fir training data in idomaar format   
--test-uri URI for test data in Idomaar format   

### Troubleshooting   
**Error "setting certificate verify locations:" on Ubuntu linux**
This error can be resolved with the following command:   
` sudo cp -s /etc/ssl/certs/ca-certificates.crt /etc/pki/tls/certs/ca-bundle.crt`   