# S3 Object Lock

## 1. What is S3 Object Lock?

Amazon S3 Object Lock is a data protection feature that prevents objects from being deleted or overwritten for a specified period or indefinitely.

It uses the **Write Once, Read Many (WORM)** model.

Once an object version is protected, it cannot be permanently deleted or modified unless the applicable protection rules allow it.

S3 Object Lock requires S3 Versioning to be enabled.

## 2. Why Do We Need S3 Object Lock?

S3 Object Lock is commonly used for:

- Protecting critical business data
- Preventing accidental deletion
- Protecting backups against ransomware
- Maintaining regulatory compliance
- Preserving financial records
- Protecting security and audit logs
- Implementing immutable storage

## 3. How S3 Object Lock Works

S3 Object Lock protects individual object versions rather than the entire object key.

```text
S3 Bucket
    |
    |-- Versioning Enabled
    |
    |-- Object: report.pdf
         |
         |-- Version 1 (Locked)
         |-- Version 2 (Locked)
         |-- Version 3 (Unlocked)
```

When an object version is locked:

- Users can read and download the object.
- Users cannot permanently delete the protected version.
- Uploading an object with the same name creates a new version.
- A normal delete request may create a delete marker.
- The protected object version remains stored in the bucket.

## 4. S3 Object Lock Protection Types

S3 Object Lock provides two protection mechanisms:

1. Retention Period
2. Legal Hold

Both mechanisms can be applied to the same object version.

## 5. Retention Period

A retention period protects an object version until a specified date.

For example:

```text
Object: financial-report.pdf
Retention Period: 365 Days
Retention Mode: Compliance
```

The object version remains protected until its retention period expires.

S3 supports two retention modes:

- Governance Mode
- Compliance Mode

## 6. Governance Mode

Governance mode prevents users from permanently deleting protected object versions or changing their retention settings unless they have special permissions.

Users with the following permission can bypass governance retention:

```text
s3:BypassGovernanceRetention
```

The request must also explicitly specify that governance retention should be bypassed.

### Use Cases

- Internal company backups
- Testing retention policies
- Accidental deletion protection
- Enterprise data protection

## 7. Compliance Mode

Compliance mode provides stricter protection than governance mode.

When an object version is protected using compliance mode:

- No user can permanently delete the protected version during retention.
- Even the AWS account root user cannot delete it.
- The retention period cannot be shortened.
- The retention mode cannot be changed.
- The retention period can be extended with appropriate permissions.

### Use Cases

- Banking and financial records
- Government records
- Healthcare records
- Regulatory compliance
- Long-term audit records

## 8. Governance Mode vs Compliance Mode

| Feature | Governance Mode | Compliance Mode |
|---------|-----------------|-----------------|
| Accidental deletion protection | Yes | Yes |
| Privileged user bypass | Supported | Not supported |
| Root user bypass | Possible with required permissions and request | Not supported |
| Shorten retention period | Possible with bypass permission | Not supported |
| Extend retention period | Supported | Supported |
| Testing and development | Suitable | Generally not recommended |
| Regulatory compliance | Depends on requirements | Suitable for strict retention requirements |

## 9. Legal Hold

A legal hold protects an object version without specifying an expiration date.

Unlike a retention period, a legal hold remains active until an authorized user explicitly removes it.

Legal hold has two states:

- ON
- OFF

Users require the following permission to apply or remove a legal hold:

```text
s3:PutObjectLegalHold
```

### Example

```text
Object: investigation-report.pdf
Legal Hold: ON
Expiration Date: None
```

The object version remains protected until the legal hold is removed.

### Use Cases

- Legal investigations
- Court proceedings
- Security incident investigations
- Digital evidence preservation
- Internal audits

## 10. Retention Period vs Legal Hold

| Feature | Retention Period | Legal Hold |
|---------|------------------|------------|
| Expiration date | Required | Not required |
| Automatic expiration | Yes | No |
| Protection modes | Governance and Compliance | ON or OFF |
| Duration | Fixed until retention date | Indefinite until removed |
| Common use case | Backup and compliance | Legal investigations |

## 11. Default Bucket Retention

S3 allows you to configure a default retention policy at the bucket level.

For example:

```text
Bucket: company-backups
Object Lock: Enabled
Default Retention Mode: Governance
Default Retention Period: 30 Days
```

New object versions uploaded without explicit retention settings automatically receive the bucket's default retention settings.

Default retention settings do not automatically apply to existing object versions.

## 12. Important Considerations

- S3 Object Lock requires S3 Versioning.
- Object Lock can be enabled on new or existing general-purpose S3 buckets.
- Once Object Lock is enabled, it cannot be disabled.
- Versioning cannot be suspended on an Object Lock-enabled bucket.
- Object Lock protects individual object versions.
- Object Lock does not prevent uploading new versions.
- Lifecycle policies cannot permanently delete protected object versions before their protection allows it.
- Protected object versions continue to incur storage charges.
- Object Lock does not replace encryption, IAM policies, or backup strategies.

---

# LAB: Implementing S3 Object Lock

## Lab Objective

In this lab, we will:

- Create an S3 bucket with Object Lock enabled.
- Configure governance mode.
- Upload and protect an object.
- Test object version deletion.
- Configure and test a legal hold.
- Remove the protection and clean up resources.

## Prerequisites

- AWS Account
- Access to AWS Management Console
- Required S3 permissions

## Step 1: Create an S3 Bucket

1. Log in to the AWS Management Console.
2. Navigate to Amazon S3.
3. Click **Create bucket**.

Configure the following settings:

| Configuration | Value |
|---------------|-------|
| Bucket Type | General Purpose |
| Bucket Name | object-lock-lab-yourname |
| AWS Region | us-east-1 |
| Object Ownership | Bucket owner enforced |
| Block Public Access | Enabled |
| Bucket Versioning | Enabled |
| Object Lock | Enabled |

Under **Advanced settings**, enable Object Lock and acknowledge the warning.

Click **Create bucket**.

> Once Object Lock is enabled, it cannot be disabled on the bucket.

## Step 2: Configure Default Retention

1. Open the newly created S3 bucket.
2. Navigate to the **Properties** tab.
3. Scroll down to **Object Lock**.
4. Click **Edit**.
5. Enable **Default retention**.

Configure:

| Configuration | Value |
|---------------|-------|
| Retention Mode | Governance |
| Retention Period | 1 Day |

6. Click **Save changes**.

> Governance mode is used in this lab because authorized users can bypass the retention period during cleanup.

## Step 3: Create a Sample File

Create a file named `backup.txt`.

```text
This is a critical company backup file.
This file is protected using Amazon S3 Object Lock.
```

## Step 4: Upload the File

1. Navigate to the **Objects** tab.
2. Click **Upload**.
3. Click **Add files**.
4. Select `backup.txt`.
5. Click **Upload**.

The newly uploaded object version automatically receives the default governance retention policy.

## Step 5: Verify Object Lock

1. Navigate to the **Objects** tab.
2. Enable **Show versions**.
3. Select the version of `backup.txt`.
4. Open its properties.
5. Locate the Object Lock retention settings.

Expected configuration:

```text
Retention Mode: Governance
Retain Until Date: One day after upload
Legal Hold: OFF
```

## Step 6: Test Permanent Object Deletion

1. Navigate to the **Objects** tab.
2. Enable **Show versions**.
3. Select the protected version of `backup.txt`.
4. Click **Delete**.
5. Confirm permanent deletion without bypassing governance retention.

Expected result:

```text
Access Denied
```

The protected object version cannot be permanently deleted unless governance retention is explicitly bypassed by an authorized user.

> Deleting an object without selecting its version may create a delete marker instead of permanently deleting the protected version.

## Step 7: Test Object Versioning

Modify the contents of `backup.txt`.

```text
This is the updated version of the company backup file.
```

Upload the file again using the same filename.

Enable **Show versions**.

Expected result:

```text
backup.txt
    |
    |-- Version 2 (Latest)
    |
    |-- Version 1 (Protected)
```

The original object version remains protected, while S3 creates a new object version.

## Step 8: Configure Legal Hold

1. Enable **Show versions**.
2. Select a version of `backup.txt`.
3. Navigate to its properties.
4. Locate **Object Lock legal hold**.
5. Click **Edit**.
6. Enable legal hold.
7. Save changes.

Expected result:

```text
Legal Hold: ON
```

The selected object version is now protected indefinitely until an authorized user removes the legal hold.

Even if its retention period expires, the legal hold continues to protect the object version.

## Step 9: Verify Using AWS CLI (Optional)

List object versions:

```bash
aws s3api list-object-versions \
  --bucket object-lock-lab-yourname
```

Check the retention configuration:

```bash
aws s3api get-object-retention \
  --bucket object-lock-lab-yourname \
  --key backup.txt \
  --version-id <VERSION-ID>
```

Check legal hold status:

```bash
aws s3api get-object-legal-hold \
  --bucket object-lock-lab-yourname \
  --key backup.txt \
  --version-id <VERSION-ID>
```

## Step 10: Clean Up Resources

To avoid unnecessary AWS charges:

1. Disable the legal hold on all protected object versions.
2. Remove the bucket's default retention configuration.
3. Delete protected object versions using governance bypass permissions or wait until retention expires.
4. Delete all remaining object versions and delete markers.
5. Delete the S3 bucket.

To bypass governance retention using AWS CLI:

```bash
aws s3api delete-object \
  --bucket object-lock-lab-yourname \
  --key backup.txt \
  --version-id <VERSION-ID> \
  --bypass-governance-retention
```

Required permissions include:

```text
s3:DeleteObjectVersion
s3:BypassGovernanceRetention
```

> Do not use compliance mode for a temporary lab. Protected versions cannot be permanently deleted before the retention period expires.

---

## Real-World Production Architecture

```text
Application Servers
        |
        v
Automated Backup Process
        |
        v
Amazon S3 Backup Bucket
        |
        |-- Versioning
        |-- Object Lock
        |-- SSE-KMS Encryption
        |-- IAM Access Control
        |-- Lifecycle Policies
        |
        v
Immutable Backup Storage
```

This architecture helps organizations protect critical backups against accidental deletion, unauthorized modification, and ransomware attacks.

## Summary

- S3 Object Lock provides immutable object storage using the WORM model.
- Governance mode supports authorized retention bypass.
- Compliance mode prevents retention bypass, even by the root user.
- Legal hold protects object versions indefinitely until removed.
- Default retention automatically protects new object versions.
- Object Lock requires S3 Versioning.
- Object Lock is commonly used for immutable backups, audit logs, regulatory compliance, and ransomware protection.

## Official AWS Documentation

- [Amazon S3 Object Lock](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lock.html)
- [Configuring S3 Object Lock](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lock-configure.html)
- [Managing S3 Object Lock](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lock-managing.html)
