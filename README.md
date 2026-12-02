# IAM
<br>
<br>

# EXPERIMENT NO. 6
Login into AWS and Implement Identity Management Using Amazon IAM
<br>
<br>

# Aim
To create and configure IAM users and groups in AWS, assign permissions using IAM policies, enable console access, and verify role-based access to Amazon S3.
<br>

# Requirements
AWS Account, 
Internet connection, 
Web browser,
Amazon S3 bucket 
<br>

# Procedure

### Step 1: Login to AWS Management Console
1.Open a web browser. 
2.Go to the AWS Management Console. 
3.Sign in using the AWS account credentials. 
4.Search for IAM using the AWS search bar. 
5.Open IAM (Identity and Access Management). 

<img width="1917" height="911" alt="Screenshot 2026-12-02 101921" src="https://github.com/user-attachments/assets/456e4a1e-a8e5-417e-87bd-7861f86ac71e" />
<br>
<br>

### Step 2: Create an IAM Group
1.In the IAM dashboard, select User groups from the left-side menu. 
2.Click Create group. 
3.Enter the group name:
cloudSecurity_2026
4.Do not add users at this stage if the user will be created separately. 
5.Click Create user group. 
The group cloudSecurity_2026 is now created.

<img width="1917" height="912" alt="Screenshot 2026-12-02 102149" src="https://github.com/user-attachments/assets/54e13f45-5a06-4663-94c6-bebd6b579fbb" />
<br>
<br>

### Step 3: Attach an IAM Policy to the Group
1.Open the cloudSecurity_2026 group. 
2.Select the Permissions tab. 
3.Click Add permissions. 
4.Select Attach policies directly. 
5.Search for:
AmazonS3ReadOnlyAccess
6.Select the checkbox for AmazonS3ReadOnlyAccess. 
7.Click Next and then Add permissions. 
The group now has read-only access to Amazon S3.

<img width="1917" height="910" alt="Screenshot 2026-12-02 102325" src="https://github.com/user-attachments/assets/693ef726-f8d2-43a4-8b75-1ec4f9bb1ad9" />
<br>
<br>

### Step 4: Create an IAM User
1.From the IAM navigation menu, select Users. 
2.Click Create user. 
3.Enter the username:
student01
4.Click Next. 

<img width="1917" height="908" alt="Screenshot 2026-12-02 102544" src="https://github.com/user-attachments/assets/18abc47d-8add-4852-85aa-e8ac5417e62c" />
<br>
<br>

### Step 5: Add the User to the IAM Group
1.On the Permissions page, select Add user to group. 
2.Select:
cloudSecurity_2026
3.Click Next. 
4.Review the configuration. 
5.Click Create user. 
The user is now a member of the cloudSecurity_2026 group.

<img width="1917" height="916" alt="Screenshot 2026-12-02 102634" src="https://github.com/user-attachments/assets/2aa8f608-9e7c-4bc9-9949-d266c62a8575" />
<br>
<br>

### Step 6: Verify User Permissions
1.Open IAM → Users. 
2.Click student01. 
3.Open the Permissions tab. 
4.Verify that the following policy is displayed:
AmazonS3ReadOnlyAccess
5.Check the Attached via column. 
6.It should indicate that the policy is attached through:
Group: cloudSecurity_2026
This demonstrates:
student01
↓
cloudSecurity_2026
↓
AmazonS3ReadOnlyAccess
↓
Amazon S3 Read-only Access

<img width="1917" height="916" alt="Screenshot 2026-12-02 102753" src="https://github.com/user-attachments/assets/dc84b4a6-5cc3-4186-b4a9-f5605b8b6026" />
<br>
<br>

### Step 7: Enable Console Access
Initially, console access for student01 may be disabled.
1.Open IAM → Users → student01. 
2.Select Security credentials. 
3.Locate Console access / AWS Management Console access. 
4.Enable console access. 
5.Create a console password for student01. 
6.Complete the configuration. 
Note: Do not share the password with other users.
<br>
<br>


### Step 8: Obtain the AWS Account ID
The IAM user login requires the AWS account ID.
1.Your AWS account ID is a 12-digit number. 
2.It can be found in the AWS account information. 
3.For the demonstration account used in this experiment, the account ID was:
360416501079
Students should use their own AWS account ID when performing the experiment.

<img width="892" height="591" alt="Screenshot 2026-12-02 102944" src="https://github.com/user-attachments/assets/320a317b-c867-451f-8262-c79b0fc4dab2" />
<br>
<br>

### Step 9: Login as the IAM User
1.Sign out from the current AWS administrator/root session. 
2.Open a new browser window or Incognito/Private window. 
3.Open the AWS sign-in page. 
4.Select IAM user login. 
5.Enter the AWS account ID. 
6.Enter the IAM username:
student01
7.Enter the password created in Step 7. 
8.Click Sign in. 
The AWS Management Console should now open under the IAM user student01.
<br>
<br>

### Step 10: Verify Amazon S3 Access
1.After logging in as student01, search for S3. 
2.Open Amazon S3. 
3.Select General purpose buckets. 
4.Verify that the previously created S3 bucket is visible. 
5.Open the bucket. 
6.Verify that the user can view the bucket and its objects. 
This confirms that the IAM policy is providing S3 read access.

<img width="1917" height="925" alt="Screenshot 2026-12-02 103503" src="https://github.com/user-attachments/assets/7b9e2afd-3072-4bdc-9a8d-9f9a7203fe77" />

<br>
<br>

### Step 11: Verify Least-Privilege Access
The user student01 has been assigned:
AmazonS3ReadOnlyAccess
Therefore, the user should have read access but should not have permission to perform S3 write/delete operations.
For testing:
1.Open the S3 bucket as student01. 
2.Observe the available operations. 
3.Do not delete any existing object. 
4.If you test an upload operation, do not use an important file. 
5.The actual permission check occurs when AWS attempts the S3 operation. 
6.A read-only user should receive an Access Denied response for unauthorized write/delete operations. 
Important: The S3 console may display an Upload button even when the user does not have permission to complete the upload. The presence of the button alone does not prove that upload permission exists.

<img width="1917" height="915" alt="Screenshot 2026-12-02 103541" src="https://github.com/user-attachments/assets/cca11507-75dc-403d-93c7-e1ed740452f8" />
<br>
<br>

# Expected Result
The IAM group cloudSecurity_2026 is successfully created and assigned the AmazonS3ReadOnlyAccess policy. The IAM user student01 is successfully created, added to the group, and provided with AWS Management Console access. The user can log in to AWS and access the assigned S3 resources according to the permissions inherited from the group.
<br>
<br>

# Result
Thus, Identity and Access Management (IAM) was successfully implemented in AWS by creating an IAM group, assigning an S3 read-only policy, creating an IAM user, enabling console access, and verifying permission-based access to Amazon S3.
