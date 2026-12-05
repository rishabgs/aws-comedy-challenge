# aws-comedy-challenge
AWS Comedy Cloud Challenge - completed missions and evidence by Rishab GS
# AWS Comedy Cloud Challenge

**Participant:** GS Rishab
**GitHub Username:** rishabgs
**GitHub Profile:** [https://github.com/rishabgs](https://github.com/rishabgs)
## Live Project Links

**Nesamani Painting Company Website (S3):**  
http://nesamani-rishabgs.s3-website-ap-southeast-2.amazonaws.com

**Vadivelu Dialogue Machine (AWS Lambda):**  
https://7eh5co53gqpqe3mtdfbptjezqe0iyebk.lambda-url.ap-southeast-2.on.aws/

## Important Implementation Notes

### 1. AWS Region Selection

The Mumbai region (`ap-south-1`) was not working during my setup. After discussing the issue with **Nakulan, an event team member**, I was advised that using the Sydney region (`ap-southeast-2`) was acceptable. Therefore, I completed the AWS missions in the Sydney region.

### 2. IAM Account Selection

The college-provided AWS project account did not have the required IAM user-group functionality available. Since creating IAM groups and assigning group-based permissions was essential for Mission 2, I followed the guidance to create a separate personal AWS account and successfully completed the mission there. Due to this account limitation and the time required to set up a new account, Mission 2 was completed separately after the other missions.

## Missions Completed

| Mission | Description                                             | Status    |
| ------- | ------------------------------------------------------- | --------- |
| 1       | Vada Poche! — AWS Budget and Root MFA                   | Completed |
| 2       | Kaipulla's Sangam — IAM User, Group and Permissions     | Completed |
| 3       | Nesamani's Painting Company — S3 Static Website Hosting | Completed |
| 4       | Andha Innoru Vazhaipazham — S3 Object Versioning        | Completed |
| 5       | Vadivelu Dialogue Machine — AWS Lambda Function URL     | Completed |

## Evidence and Deliverables

The following files contain the implementation evidence for the completed missions:

1. `1-budget.png` — Zero-spend budget configuration
2. `1-mfa.png` — Root account MFA configuration
3. `2-iam.png` — IAM user, group membership and ReadOnlyAccess policy
4. `3-website.png` — S3 static website
5. `index.html` — Website source file
6. `4-versions.png` — S3 object versions and delete marker
7. `5-lambda.png` — Lambda Function URL response

## Technologies and AWS Services Used

- Amazon S3
- AWS Identity and Access Management (IAM)
- AWS Lambda
- AWS Budgets
- Multi-Factor Authentication (MFA)
- GitHub

---

**All five missions have been completed, and the required evidence files are included in this repository.**
