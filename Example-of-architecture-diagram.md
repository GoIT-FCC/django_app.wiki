```mermaid
---
title: Architecture diagram
---
graph TB
  request("User request")
  subgraph vpc["Virtual Private Cloud"]
    subgraph public_subnet["Public subnet"]
      alb("`Application Load Balancer
      *(managed by Beanstalk)*`")
    end
    subgraph private_subnet["Private subnet"]
      subgraph asg["Autoscaling group"]
        instance2("EC2 instance 2")
        instance1("EC2 instance 1")
      end
      rds[("RDS (PostgreSQL)")]
    end
  end
  cloudwatch("CloudWatch")
  sns("SNS")

  request --> alb
  alb --> asg
  instance1 --> rds
  instance2 --> rds
  alb -.metrics.-> cloudwatch
  asg -.metrics.-> cloudwatch
  cloudwatch --alerts--> sns
```