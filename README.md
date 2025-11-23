# Class7-Auto Scaing Group (ASG)

create (terraform files).tf files:

0-auth
1-vpc (virtual public cloud)
2-subnets
3-igw (internet gateway)
4-nat (nat gateway)
5-route (route tables)
6-SG (security group)
6a-sg-lb (security group for load balancers)
7-EC2
8-launch template
9-target group
10-lb (load balancer)
11-asg (auto scaling group)

At one file at a time reference the code, references must 
When creating each file (if copying codes or otherwise), refererence the registries. https://registry.terraform.io/providers/hashicorp/aws/5.83.1/docs/resources/autoscaling_group.html

in Terraform VS Code Git Terminal run the following commands for each file created one at a time!:

terraform I(V)PAD:
terraform init
terraform validate
terraform plan
terraform apply

after successfully checking the AWS console perform the teardown within the terminal running this command:
terraform destroy
