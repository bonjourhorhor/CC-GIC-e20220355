# Midterm Practical Exam — Variant 7 (Golden AMI Web Fleet with Target-Tracking Scaling)

- **Student name:** Luy Lyhor
- **Student ID:** e20220355
- **Learner Lab user name:** user4518520=Lyhor
- **Date completed:** 2026-12-04

## 1. Custom VPC & Routing
![scale-vpc subnets and public route table](images/01-scale-vpc-routing.png)

## 2. Golden AMI
![golden-web-v1 available, builder terminated](images/02-golden-ami-available.png)

## 3. Launch Template
![golden-lt details](images/03-golden-lt-details.png)

## 4. Security Group Chaining
![app-sg allows HTTP from lb-sg only](images/04-app-sg-chained.png)

## 5. Target-Tracking Policy
![cpu50-policy on golden-asg](images/05-cpu50-policy.png)

## 6. Load Test & Scale-Out
![CPU load and AlarmHigh in alarm](images/06-load-alarm-firing.png)
![Scale-out activity and two healthy targets](images/07-scale-out-healthy.png)

## 7. Page Through the Load Balancer
![Golden AMI page through golden-alb](images/08-alb-golden-page.png)

## 8. README Question
**Started but not enabled — what happens at scale-out, and why (1–3 sentences):**

The new instances launched by golden-asg would boot from golden-web-v1 with Apache installed but not running, so nothing would listen on port 80 and the golden-tg health checks would fail. Because the ASG uses ELB health checks, it would mark those instances unhealthy and keep terminating and replacing them, so scale-out would never add serving capacity. This happens because `systemctl start` only starts httpd for the current session on ami-builder, while only `systemctl enable` creates the boot-time link that is saved into the AMI.

## Clean-Up Confirmation
- [ ] `golden-asg`, `golden-lt`, `golden-alb`, `golden-tg`, AMI `golden-web-v1` (deregistered) and its snapshot, `app-sg`, `lb-sg`, `scale-igw`, and `scale-vpc` deleted.