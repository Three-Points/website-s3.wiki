Following the manual for creating the cloud infrastructure, this documentation focus on the next architecture:

![image](https://github.com/Three-Points/website-s3/blob/development/project/assets/infra.png)

>**Note.**
>This project is built with terraform HCL. You can see with more detail the definition of each file in [repository](https://github.com/Three-Points/website-s3).

### Configuration VPC through Security Group

In this section, We will declare 2 security groups for web application and server.

```HCL
resource "aws_security_group" "security_group_http" {
  name        = "WebApp-SG"
  description = "Allow HTTP inbound traffic"
}

resource "aws_security_group" "security_group_db" {
  name        = "DB-SG"
  description = "Allow MySQL DB inbound traffic"
}
```

Those resources definitions enable ingress on 80 and 3306 ports.
> **Note.**
> Only the `security_group_db` will access from `security_group_http`.

![image](https://github.com/Three-Points/website-s3/blob/development/project/assets/http.png)
![image](https://github.com/Three-Points/website-s3/blob/development/project/assets/mysql.png)

### Database Instance

For Database, We will use MySQL v5.7.34.

```HCL
resource "aws_db_instance" "default" {
  engine                 = "mysql"
  engine_version         = "5.7.34"
}
```

Here, for purposes of this workshop we will define a basic database instance attached to `security_group_db`.

![image](https://github.com/Three-Points/website-s3/blob/development/project/assets/db.png)

### Web Application Instance

For this section, We will use [Packer](https://www.packer.io/) for creating AMI server.

```JSON
{
  "builders": [
    {
      "type": "amazon-ebs",
      "access_key": "{{user `aws_access_key`}}",
      "secret_key": "{{user `aws_secret_key`}}",
      "region": "us-east-1",
      "source_ami": "ami-0022f774911c1d690",
      "source_ami_filter": {
        "most_recent": true
      },
      "instance_type": "t2.micro",
      "ami_name": "packer-linux {{timestamp}}",
      "ssh_username": "ec2-user"
    }
  ],
  "provisioners": [
    {
      "type": "shell",
      "script": "scripts/server.sh"
    }
  ]
}
```
Also, as start point for creation:
```BASH
#!/bin/bash
sudo yum -y install httpd php mysql php-mysql

case $(ps -p 1 -o comm | tail -1) in
systemd) systemctl enable --now httpd ;;
init)
  chkconfig httpd on
  service httpd start
  ;;
*) echo "Error starting httpd (OS not using init or systemd)." 2>&1 ;;
esac

if [ ! -f /var/www/html/bootcamp-app.tar.gz ]; then
  cd /var/www/html
  wget https://s3.amazonaws.com/immersionday-labs/bootcamp-app.tar
  tar xvf bootcamp-app.tar
  chown apache:root /var/www/html/rds.conf.php
fi

sudo yum -y update
```

For using Packer with the above, We will exec `packer build ami.json` then We will have an AMI of our server.

![image](https://github.com/Three-Points/website-s3/blob/development/project/assets/ami.png)

With that, We can define our EC2 instance for deploying our web server attached to `security_group_http`.

```HCL
resource "aws_instance" "ec2" {
  ami                    = "ami-0a874daec5f3f65de"
  instance_type          = "t2.micro"
}
```
Finally enter to public IPv4 DNS url

![image](https://github.com/Three-Points/website-s3/blob/development/project/assets/ec2.png)