### Idomaar prerequisites
Install Vagrant from [https://www.vagrantup.com/] and VirtualBox from [https://www.virtualbox.org/].   
On linux system use the provided packages on "www.vagrantup.com" site, don't use the vagrant provided with standard repo. We recommend vagrant 1.6.x.   
For the AWS-based Evaluation make sure that the vagrant-aws-plugin is installed (`$ vagrant plugin install vagrant-aws`).    In addition it is usually required to run:   
`vagrant box add dummy https://github.com/mitchellh/vagrant-aws/raw/master/dummy.box`


On windows machine you should install git-shell or other bash environment in order to be able to run the ssh command. You can use the "git bash" shell from https://git-scm.com/download/win.   

The evaluation framework can be run both on local Vagrant installation or Amazon AWS, access the following pages for specific guides:   
* [Virtualbox](https://github.com/crowdrec/idomaar/wiki/Getting-Started---VirtualBox)
* [Amazon AWS](https://github.com/crowdrec/idomaar/wiki/Getting-Started---Amazon-AWS)

### Troubleshooting   
**Error "setting certificate verify locations:" on Ubuntu linux**
This error can be resolved with the following command:   
` sudo cp -s /etc/ssl/certs/ca-certificates.crt /etc/pki/tls/certs/ca-bundle.crt`   