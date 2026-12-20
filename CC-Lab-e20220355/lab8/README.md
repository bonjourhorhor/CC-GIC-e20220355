# Cloud Lab 8 Submission — Cost Estimation

Copy this template to `cc-lab-YOUR_ID/lab8/README.md` in your own repository. Follow [the instructions](lab8-instruction.md). Put your screenshots in `lab8/images/` and your CSV export in `lab8/estimate.csv`.

- **Student name: Luy Lyhor**
- **Student ID:* e20220355*
- **Date completed: 20/12/2026**
- **Public estimate link:** <paste the link from the Share dialog here>
- **CSV export:** [estimate.csv](estimate.csv)

---![alt text](image.png)

## 1. Services added

![My Estimate with three services](images/01-services-added.png)

## 2. Load balancer configuration

![Elastic Load Balancing configuration](images/02-load-balancer.png)

## 3. EC2 configuration

![EC2 configuration](images/03-ec2.png)

## 4. Cost summary

![Estimate summary](images/04-summary.png)

| Service | Monthly cost (USD) | 12-month cost (USD) |
|---|---:|---:|
| Elastic Load Balancing | | |
| Amazon EC2 | | |
| Amazon RDS for MySQL | | |
| **Total** | | |

## 5. CSV export

![CSV export](images/05-csv-export.png)

## 6. Shared link

![Share dialog](images/06-share-link.png)

---

## Questions

1. **Amazon RDS for MySQL** costs the most: **263.17 USD/month** (3,158.04 USD for 12 months), about 76% of the total. One reason from its configuration is the **Multi-AZ** deployment: AWS runs two `db.m6g.large` database instances (a primary plus a standby copy in another Availability Zone) 24 hours a day, and the 100 GB gp2 storage is kept in both zones, so you pay for almost double the database resources.

2. With **Single-AZ**, the RDS cost drops from **263.17 USD** to **140.71 USD per month**, about **122 USD less (roughly −47%)**, because only one database instance runs. What you lose is **high availability**: there is no standby copy in a second Availability Zone and no automatic failover, so if the instance or its Availability Zone fails, or during maintenance, the database (and the web application that uses it) is down until it is recovered.

3. With **Daily spike traffic**, only 1 instance runs most of the time, and the second instance runs only during the daily peak (about 8.5 hours on weekdays). That is about **915 instance-hours per month** instead of **1,460** for 2 instances running all the time (2 × 730 hours). With **On-Demand** pricing you pay per hour, so you only pay for the extra capacity when it is actually needed.

4. Estimating the cost **before** deploying lets you know the monthly and yearly cost before spending any money. You can compare options (e.g. Multi-AZ vs Single-AZ, instance sizes, On-Demand vs Savings Plans), choose a design that fits your budget, and **avoid unexpected or very high bills** after the architecture is running. It also gives a clear estimate (link + CSV) to share with a team or manager for approval.

## AI note (optional)

I used an AI assistant (Claude) to help me build the estimate in AWS Pricing Calculator and explain the results. One suggestion it gave was to compare Multi-AZ and Single-AZ by editing the RDS service and reading the new monthly cost without saving it. I checked it by opening the RDS service, switching to Single-AZ (the monthly cost went from 263.17 to 140.71 USD), then pressing **Cancel** and confirming that the estimate total stayed at 4,161.96 USD.
## AI note (optional)

One suggestion an AI tool gave you and how you checked it.