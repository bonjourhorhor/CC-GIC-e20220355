# Cloud Lab 6 Submission — S3 Events with AWS Lambda

Copy this template to `cc-lab-YOUR_ID/lab6/README.md` in your own repository. Follow [the instructions](lab6-instruction.md). Put your screenshots in `lab6/images/` and your function code in `lab6/lambda_function.py`.

- **Student name: Luy Lyhor**
- **Student ID: e20220355**
- **Learner Lab user name: Lyhor**
- **Bucket name:**
- **Date completed:16/12/2026**

---

## Files sorted by type

![Uploaded file moved into its type folder](images/01-s3-organized.png)

Which files did you upload, and which folders did the function create?

## CloudWatch logs

![CloudWatch log events](images/02-cloudwatch-logs.png)

## Function code

My function code is in [lambda_function.py](lambda_function.py).

---

## Questions

1. Describe, step by step, what happens from the moment you click **Upload** until the log line appears in CloudWatch. Name each AWS service involved.
2. Why was the trigger limited to **PUT** events? What would happen with **All object create events**?
3. The function uses `LabRole`. Which two permissions does this role need for the function to work?
4. You never started or stopped a server in this lab. Who runs your code, and what do you pay for?


Answer: 
 **From Upload to the log line:**
   1. I upload a file (e.g. `cat.png`) to my bucket in **Amazon S3**. S3 stores it with a **PUT** request.
   2. S3 sees the `s3:ObjectCreated:Put` event and, because of the trigger, sends an event message to **AWS Lambda**. The message contains the bucket name and the object key.
   3. **Lambda** starts my function `education-lambda-function` (Python 3.12) using the **IAM** role `LabRole`, which gives it permission to use S3 and CloudWatch.
   4. The function reads the bucket and key from the event, finds the file type from the extension (`png`), copies the file to `png/cat.png` and deletes the original from the root of the bucket.
   5. It lists the objects in the bucket, counts the files in each folder, and runs `print()` for each one, e.g. `We have 2 png file(s).`
   6. Lambda sends everything the function prints, plus the START / END / REPORT lines, to **Amazon CloudWatch Logs**, in the log group `/aws/lambda/education-lambda-function`. A new log stream appears there, and I can read the log line in the **Log events** page.

   Services involved: Amazon S3, AWS Lambda, AWS IAM (LabRole), Amazon CloudWatch Logs.

2. **Why only PUT:** the function writes to the **same bucket** that triggers it. Uploading a file is a **PUT** event, but the function's `copy_object` is a **Copy** event. Because the trigger listens only to PUT, the function's own copy does not start it again.
   With **All object create events**, the copy would also count as a new object, so the function would run again for its own copy. With this code, the second run tries to copy `png/cat.png` onto itself, which S3 refuses, so it fails and Lambda retries it. With code that writes a new key each time, it would become an **endless loop** (recursive invocation) that keeps creating objects and running the function, which wastes money.

3. **The two permissions LabRole needs:**
   - **Amazon S3 access** to the bucket: read, write and delete objects and list the bucket (`s3:GetObject`, `s3:PutObject`, `s3:DeleteObject`, `s3:ListBucket`), so the function can copy, delete and count the files.
   - **CloudWatch Logs write access** (`logs:CreateLogGroup`, `logs:CreateLogStream`, `logs:PutLogEvents`), so the function's `print()` output is saved as log events.


4. **Who runs the code:** **AWS** runs it. Lambda is **serverless**: AWS creates, runs, scales and stops the servers behind the scenes. The code only runs when an event (a file upload) triggers it.
   **What I pay for:** only what I use. I pay for the **number of requests (invocations)** and the **compute time** each run takes, based on its duration and the memory it has (here 128 MB, about 0.4 seconds per run). Nothing is charged while no files are uploaded. I also pay a very small amount for storing the files in S3 and for the S3 requests.

