#-------------------CloudStack Provider initiation---------------------------------------------#

terraform {
  required_providers {
    cloudstack = {
      source = "cloudstack/cloudstack"
      version = "0.4.0-RC1"
    }
  }
}

#-------------------CloudStack environment variables---------------------------------------------#

variable "cloudstack_api_url" {
  type = string
  default = "http://10.0.34.61:8080/client/api"
}

variable "cloudstack_api_key" {
  type = string
  default = "0hxkRrWXiYo1gzgrvn2-PQ7ydArs2VIsxxo5gGIM08A92OIdpdLRGMkLqbFuskUFDr2u_azSCNPQNWUYo2ZS1Q"
}

variable "cloudstack_secret_key" {
  type = string
  default = "tG-Xwrp98Z2Uzcq9GuEnGi9vJ3TUxmwT91wGPkyGH4py8WlSGBEH8yI-SMvLRJZKdc4fS1TSL8DyFcztmaveWQ"
}

#-------------------CloudStack zone details---------------------------------------------#

variable "zoneId" {
  type = string
  default = "a9bc711a-6296-4412-a03a-e6d0ae6152bb"
}

#-------------------CloudStack template details---------------------------------------------#

variable "templateId" {
  type = string
  default = "9840c155-7f38-11ec-852c-1e00720002d0"
}

#-------------------CloudStack template details---------------------------------------------#

variable "serviceOfferingId" {
  type = string
  default = "91ea07ab-23cb-4db5-93d6-ec3c329574ba"
}

#-------------------Terraform and CloudStack linking---------------------------------------------#

provider "cloudstack" {
  # Configuration options
  api_url    = "${var.cloudstack_api_url}"
  api_key    = "${var.cloudstack_api_key}"
  secret_key = "${var.cloudstack_secret_key}"
}




#-------------------------------------------------------------------------------------------#
#-------------------------------------------------------------------------------------------#
#-------------------------------------------------------------------------------------------#
#-------------------------------------------------------------------------------------------#
#-------------------Resource creations begin from here--------------------------------------#
#-------------------------------------------------------------------------------------------#
#-------------------------------------------------------------------------------------------#
#-------------------------------------------------------------------------------------------#
#-------------------------------------------------------------------------------------------#





#-------------------Creating an isolated network---------------------------------------------#

resource "cloudstack_network" "N1" {
  name             = "Network1"
  cidr             = "10.200.0.0/24"
  network_offering = "DefaultIsolatedNetworkOfferingWithSourceNatService"
  zone             = "${var.zoneId}"
}

#-------------------Creating Virtual Machine---------------------------------------------#

resource "cloudstack_instance" "web" {
  name             = "VM1Test"
  display_name = "VM1Test"
  service_offering = "${var.serviceOfferingId}"
  network_id       = cloudstack_network.N1.id
  template         = "${var.templateId}"
  zone             = "${var.zoneId}"
  expunge          = "true"
}

#-------------------CloudStack Acquire IPs---------------------------------------------#

resource "cloudstack_ipaddress" "newIP1" {
  network_id = "${cloudstack_network.N1.id}"
}

resource "cloudstack_ipaddress" "newIP2" {
  network_id = "${cloudstack_network.N1.id}"
  #-------The following dependency is to avoid race condition between creations of newIP1 and newIP2-----#
  #-------newIP1 will be created first and will be picked for enabling source nat, later newIP2 can be picked for enabling static NAT-----#
  #-------If this dependency is not set, then newIP2 can be created first and picked for source nat, the next operation enabling static NAT on newIP2 will fail----#
  depends_on = [cloudstack_ipaddress.newIP1]
}

#-------------------CloudStack Enable Static NAT---------------------------------------------#


resource "cloudstack_static_nat" "default" {
  ip_address_id      = cloudstack_ipaddress.newIP2.id
  virtual_machine_id = cloudstack_instance.web.id
}

#-------------------CloudStack create firewall rule---------------------------------------------#

resource "cloudstack_firewall" "default" {
  ip_address_id = cloudstack_ipaddress.newIP1.id

  rule {
    cidr_list = ["0.0.0.0/0"]
    protocol  = "tcp"
    ports     = ["80", "443", "22"]
  }
}

#-------------------CloudStack create portforward rule---------------------------------------------#

resource "cloudstack_port_forward" "default" {
  ip_address_id = cloudstack_ipaddress.newIP1.id

  forward {
    protocol           = "tcp"
    private_port       = 22
    public_port        = 22
    virtual_machine_id = cloudstack_instance.web.id
  }
}

#-------------------CloudStack create egress rule---------------------------------------------#

resource "cloudstack_egress_firewall" "default" {
  network_id = cloudstack_network.N1.id

  rule {
    cidr_list = ["10.200.0.0/24"]
    protocol  = "tcp"
    ports     = ["80", "443", "22", "21"]
  }
}




