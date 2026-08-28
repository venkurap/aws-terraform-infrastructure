provider "aws" {
region = "us-east-1"
}
resource "aws_security_group" "web_sg" {
name   ="web-server-sg"
description="Allow HTTP and SSH traffic"

ingress{
from_port =22
to_port   =22
protocol ="tcp"
cidr_blocks=["0.0.0.0/0"]
}
}
resource"aws_instance""web_server"{
ami   ="ami-0c7217cdde317cfec"
instance_type="t2.micro"
security_groups=
[aws_security_group.web_sg.name]

tags ={
name = "Deviops-junior-Demo-server"
}
}

