# EXPERIMENT 5: AUDITING CLOUD ACTIVITY USING AWS CLOUDTRAIL
# DEVELOPED BY: DHIVYA DHARSHINI P
# REGISTER NUMBER: 212225220028

## 1. Objective

To audit and monitor cloud activity in AWS using AWS CloudTrail by viewing and analyzing recorded AWS events and identifying important audit information such as user identity, event name, event time, AWS service, region, and operation status.

## 2. Requirements

- AWS Account
- Web Browser
- Internet Connection
- Amazon S3 Access
- AWS CloudTrail

## 3. Introduction

AWS CloudTrail is a monitoring and auditing service that records activities performed in an AWS account.

It helps identify:
- Who performed an activity.
- What operation was performed.
- When the activity occurred.
- Which AWS service was involved.
- The AWS Region where the activity occurred.
- Whether the operation generated an error.

CloudTrail Event History provides a view of recent management events for auditing and monitoring purposes.

## 4. Implementation Procedure

### PART A – ACCESS AWS CLOUDTRAIL

**Step 1: Login to AWS**

1. Open the AWS Management Console.
2. Sign in using your AWS account.
3. Search for CloudTrail in the AWS search bar.
4. Select AWS CloudTrail.
5. Open the CloudTrail Dashboard.

**AWS CloudTrail Dashboard**

<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/f99f869a-0b88-4539-9e89-7f7d8cf984d9" />


### Step 2: Open Event History

1. In the CloudTrail navigation menu, select Event history.
2. View the recent AWS management events.
3. Examine the available event details.
4. Filter the events using the event name CreateBucket.

The Event History page displays:
- Event Name
- Event Time
- User Name
- Event Source
- Resource Type
- Resource Name

**CloudTrail Event History**
<img width="1917" height="1075" alt="image" src="https://github.com/user-attachments/assets/56729cf4-f9a2-4db8-ab4e-6ee65a13328f" />




### PART B – ANALYZE A CLOUDTRAIL EVENT

### Step 3: Select CreateBucket Event

1. From Event History, select the CreateBucket event.
2. Open the event details.
3. Examine the event information.
4. Identify the user, event source, AWS Region, and operation status.

### Step 4: Analyze the CreateBucket Event

The CreateBucket event indicates that an Amazon S3 bucket creation operation occurred.

**Observation Table 1: CreateBucket Event**

| Parameter | Observation |
|---|---|
| Event Time | November 05, 2026, 08:40:06 (UTC+05:30) |
| User Name | 4418b4b8-c071-70b2-1b17-2264425e2866 |
| Event Name | CreateBucket |
| Event Source | s3.amazonaws.com |
| AWS Region | ap-south-1 (Mumbai) |
| Read-only | false |
| Error Code | - (No error reported) |
| Activity | S3 bucket creation |
| Resource Type | AWS::S3::Bucket |
| Resource Name | geetha-cloud-storage-001 |
| Result | Successful (no error reported) |

**CreateBucket Event Details**

<img width="1917" height="1073" alt="image" src="https://github.com/user-attachments/assets/f4ce98d2-2f62-4859-be32-e06a46536bf0" />




### PART C – IDENTIFY ANOTHER CLOUDTRAIL EVENT

### Step 5: Select Another Event

1. Return to CloudTrail → Event History.
2. Select another available event.
3. Open its details.
4. Examine the event information.

The event selected for this experiment is AutomatedDefaultVpcCreation.

This event is associated with Amazon EC2.

### Step 6: Analyze the Second Event

**Observation Table 2: AutomatedDefaultVpcCreation Event**

| Parameter | Observation |
|---|---|
| Event Time | November 04, 2026, 09:26:04 (UTC+05:30) |
| User Name | - (Not displayed) |
| Event Name | AutomatedDefaultVpcCreation |
| Event Source | ec2.amazonaws.com |
| AWS Region | ap-south-1 (Mumbai) |
| Read-only | false |
| Error Code | - (No error reported) |
| Activity | Automated default VPC creation |
| Resource Type | No resources referenced |
| Result | No error reported |

**AutomatedDefaultVpcCreation Event Details**

<img width="1916" height="1068" alt="image" src="https://github.com/user-attachments/assets/4541e15a-51fa-48ea-a1b0-87153594e921" />



### PART D – COMPARE THE EVENTS

### Step 7: Prepare the Audit Comparison

The two CloudTrail events are compared based on their event time, user identity, event name, event source, AWS Region, read-only status, and result.

**Observation Table 3: Event Comparison**

| Parameter | Event 1 | Event 2 |
|---|---|---|
| Event Time |November 05, 2026, 08:40:06 (UTC+05:30) | November 04, 2026, 09:26:04 (UTC+05:30) |
| User Name | 4418b4b8-c071-70b2-1b17-2264425e2866 | - |
| Event Name | CreateBucket | AutomatedDefaultVpcCreation |
| Event Source | s3.amazonaws.com | ec2.amazonaws.com |
| AWS Region | ap-south-1 | ap-south-1 |
| Read-only | false | false |
| Error Code | - | - |
| Activity | S3 bucket creation | Automated VPC creation |
| Result | No error reported | No error reported |

## 5. SECURITY AUDIT ANALYSIS

### Step 8: Identify Who, What, When and Where

**Event 1 – CreateBucket**

- **WHO:** 4418b4b8-c071-70b2-1b17-2264425e2866
- **WHAT:** Created an Amazon S3 bucket.
- **WHEN:** November 05, 2026, 08:40:06 (UTC+05:30)
- **WHERE:** ap-south-1 (Mumbai).
- **RESULT:** No error code was reported.

**Event 2 – AutomatedDefaultVpcCreation**

- **WHO:** User name was not displayed in the event details.
- **WHAT:** Automated default VPC creation.
- **WHEN:** November 04, 2026, 09:26:04 (UTC+05:30)
- **WHERE:** ap-south-1 (Mumbai).
- **RESULT:** No error code was reported.

### Step 9: Final Audit Table

| Event Time | User | Event Name | Service | Region | Read-only | Result | Activity |
|---|---|---|---|---|---|---|---|
| Nov 02, 2026, 11:53:38 | 4418b4b8-c071-70b2-1b17-2264425e2866 | CreateBucket | Amazon S3 | ap-south-1 | false | No error | S3 bucket creation |
| Oct 31, 2026, 20:37:57 | - | AutomatedDefaultVpcCreation | Amazon EC2 | ap-south-1 | false | No error | Automated VPC creation |

## 6. Meaning of Important CloudTrail Fields

| Field | Meaning |
|---|---|
| Event Time | Time at which the activity occurred. |
| User Name | User or identity associated with the activity. |
| Event Name | AWS operation that was performed. |
| Event Source | AWS service that generated the event. |
| AWS Region | Region where the activity occurred. |
| Read-only | Indicates whether the event was only a read operation or involved a change. |
| Error Code | Indicates whether an error occurred. |

## 7. Results and Observations

1. AWS CloudTrail was accessed successfully through the AWS Management Console.
2. Event History was used to view recorded AWS management events.
3. The CreateBucket event was analyzed to identify an Amazon S3 bucket creation operation.
4. The AutomatedDefaultVpcCreation event was analyzed to identify an Amazon EC2-related activity.
5. Both events were recorded in the ap-south-1 (Mumbai) Region.
6. Both events displayed read-only as false.
7. No error code was reported for either event.
8. The two events were compared using their audit information.

