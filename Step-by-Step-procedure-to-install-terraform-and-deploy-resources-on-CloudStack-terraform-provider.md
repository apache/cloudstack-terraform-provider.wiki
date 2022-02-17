**A sample Terraform configuration content is there at the end of this page, which you can save it in a file, apply to see how it works and then update the configuration file according to your testing.**

**Below are the steps to quickly test the provider**
1. Install terraform on your machines -> https://www.terraform.io/downloads -> this has commands to install through the command line for different OSs
2. Create a directory anywhere (Eg. terraformProvider/) and save the attached terraform configuration file (sampleTerraformConfiguration.tf) to this email in that directory. If you want to add any new resources please check the resources section here https://registry.terraform.io/providers/cloudstack/cloudstack/latest/docs
3. Update the terraform configuration file to point to your CloudStack environment. Following are the variables that need to be updated with corresponding UUIDs
> > a. variable "cloudstack_api_url"

> > b. variable "cloudstack_api_key"

> > c. variable "cloudstack_secret_key"

> > d. variable "zoneId"

> > e. variable "templateId"

> > f. variable "serviceOfferingId"

> > > Example:


> > > variable "zoneId" {

> > >   type = string

> > >   default = "a9bc711a-6296-4412-a03a-e6d0ae6152bb"

> > > }
4. Inside the directory run the following commands
> > --- `terraform init`      (This is to initialise the terraform provider which will download the version specified in terraform configuration file, in this case it is "0.4.0-RC1")

> > --- `terraform apply`   (This is to apply the configuration which deploys the resources as defined)

> > --- `terraform destroy`   (This is to destroy all the resources created above)


