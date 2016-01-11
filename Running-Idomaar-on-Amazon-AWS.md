# Prerequisites
- Amazon AWS account and API keys: the AWS_ACCESS_KEY and AWS_PRIVATEKEY generated from AWS IAM, the account must have the privileges to create machines on EC2
- SSH key: the pem file needed to access the newly created machines

# Configure the environment
Install the vagrant-aws plugin (https://github.com/mitchellh/vagrant-aws) with `vagrant plugin install vagrant-aws`.   
Chhose the region, instance type and AMI and modify the section "AMAZON AWS" of the vagrant files:
`##################
### AMAZON AWS ###
##################
AWS_REGION = 'us-west-2'
AWS_KEYPAIR_NAME ='idomaar'
AWS_INSTANCE_TYPE ='t2.small'
AWS_AMI = 'ami-5189a661' #Ubuntu Server 14.04 LTS (HVM), SSD Volume Type`

# Run on AWS
Start the environment with:
`AWS_ACCESS_KEY_ID=<YOUR_ACCESS_KEY> AWS_SECRET_ACCESS_KEY=<YOUR_SECRET> AWS_PRIVATEKEY_PATH=~/idomaar.pem`