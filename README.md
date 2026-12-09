# Experiment 5 – Auditing Cloud Activity Using AWS CloudTrail
# NAME : T. HUDAIFA MAHZUMIA #
# REG NO : 212224040119 #
## Objective

To audit and monitor cloud activity in AWS using AWS CloudTrail by viewing and analyzing recorded AWS events and identifying important audit information such as user identity, event name, event time, AWS service, region, and operation status.

## Requirements

- AWS Account
- Web Browser
- Internet Connection
- Amazon S3 Access
- AWS CloudTrail

## Procedure

### Part A – Access AWS CloudTrail

1. Log in to the AWS Management Console.
2. Search for CloudTrail in the AWS search bar.
3. Open AWS CloudTrail.
4. Navigate to Event History.
5. Review the recorded AWS activities.

<img width="1892" height="1147" alt="Screenshot 2026-12-05 104811" src="https://github.com/user-attachments/assets/ffb44031-a5d0-4b7e-b08b-fa4c1bd90100" />

<img width="1898" height="1050" alt="Screenshot 2026-12-05 105149" src="https://github.com/user-attachments/assets/970aaa63-c990-4aaa-b535-69b1356693e0" />



### Part B – Analyze the First CloudTrail Event

1. Navigate to CloudTrail → Event History.
2. Search for the `CreateBucket` event.
3. Open the event details.
4. Examine the recorded event information and JSON record.
5. Record the important event details.
<img width="1893" height="1087" alt="Screenshot 2026-12-05 105553" src="https://github.com/user-attachments/assets/3a7779a9-b462-4d83-9b5d-2d4fe591dd58" />


#### Observations

| Parameter | Observation |
|---|---|
| Event Time | December 02, 2026, 08:49:18 (UTC+05:30) |
| User Name | root |
| Event Name | CreateBucket |
| Event Source | s3.amazonaws.com |
| AWS Region | ap-south-1 |
| Read-only | false |
| Error Code | - |
| Activity | S3 bucket creation |

### Part C – Analyze the Second CloudTrail Event

1. Return to CloudTrail → Event History.
2. Search for the `AutomatedDefaultVpcCreation` event.
3. Open the event details.
4. Examine the recorded event information and JSON record.
5. Record the important event details.

<img width="1896" height="1043" alt="Screenshot 2026-12-05 105727" src="https://github.com/user-attachments/assets/0e1f62f5-aca0-4726-85f2-5af74cd927f5" />


#### Observations

| Parameter | Observation |
|---|---|
| Event Time | December 02, 2026, 09:00:22 (UTC+05:30) |
| User Name | - |
| Event Name | AutomatedDefaultVpcCreation |
| Event Source | ec2.amazonaws.com |
| AWS Region | ap-south-1 |
| Read-only | false |
| Error Code | - |
| Activity | Automated default VPC creation |


### Part D – Compare the Events

| Parameter | Event 1 | Event 2 |
|---|---|---|
| Event Time | 08:49:18 | 09:00:22 |
| User Name | root | - |
| Event Name | CreateBucket | AutomatedDefaultVpcCreation |
| Event Source | s3.amazonaws.com | ec2.amazonaws.com |
| AWS Region | ap-south-1 | ap-south-1 |
| Read-only | false | false |
| Error Code | - | - |
| Activity | S3 bucket creation | Automated VPC creation |

### Part E – Security Audit Analysis

**1. WHO?**

Event 1: The activity was associated with the root user identity.

Event 2: The username is not displayed. The event record identifies Amazon EC2 as the invoking service.

**2. WHAT?**

Event 1: An S3 bucket creation operation was performed.

Event 2: An automated default VPC creation operation was recorded.

**3. WHEN?**

CreateBucket: December 2, 2026, at 08:49:18.

AutomatedDefaultVpcCreation: December 2, 2026, at 09:00:22.

**4. WHERE?**

Both events occurred in the AWS Region `ap-south-1`.

**5. RESULT?**

Both events show `-` as the error code, indicating that no error code was recorded.

Both events have Read-only set to `false`, meaning they were write operations that involved changes to AWS resources.

### Part F – Final Audit Table

| Event Time | User | Event Name | Service | Region | Read-only | Result | Activity |
|---|---|---|---|---|---|---|---|
| 08:49:18 | root | CreateBucket | Amazon S3 | ap-south-1 | false | No error recorded | S3 bucket creation |
| 09:00:22 | - | AutomatedDefaultVpcCreation | Amazon EC2 | ap-south-1 | false | No error recorded | Automated VPC creation |


## Result

Successfully audited AWS cloud activities using AWS CloudTrail Event History. The CreateBucket and AutomatedDefaultVpcCreation events were examined based on event time, user identity, event name, event source, AWS Region, read-only status, and error status.

The experiment demonstrated how AWS CloudTrail provides an audit trail for monitoring, accountability, and investigation of cloud activities.
