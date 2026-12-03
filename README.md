# Codefinger-Style Ransomware Investigation in Amazon S3

**Team capstone project · AWS cloud security · Detection and recovery**

We built an AWS lab to investigate a Codefinger-style ransomware scenario involving compromised credentials and Amazon S3. We compared two configurations to see which actions were possible with the permissions granted, which actions generated alerts, and what recovery options remained. The investigation focused on server-side encryption with customer-provided keys (SSE-C), IAM permissions, and the separation of backup access.

![AWS Management Console showing recently visited services](./aws-console-overview.webp)

*AWS Management Console overview showing services involved in the lab, including S3, IAM, CloudTrail, EventBridge, Lambda, DynamoDB, and SNS.*

## My contribution

I configured the AWS lab infrastructure, including S3 buckets and IAM policies for both scenarios. I configured CloudTrail to capture management activity and S3 data events, set up EventBridge rules and SNS email notifications, and analyzed the resulting logs and alerts. I also documented the findings and their implications for prevention, detection, and recovery.

The simulation was a team effort. A teammate primarily ran the AWS CLI actions, which I correlated with CloudTrail events and SNS notifications.

## Lab scenarios

| Scenario | Configuration | What we evaluated |
| --- | --- | --- |
| A · Excessive permissions | Broad permissions on the target bucket and no versioning on that bucket | The impact of allowed writes and deletes, and whether those actions were visible in the logs |
| B · Hardened environment | Least-privilege permissions and a separate identity for recovery access | Whether the tested identity could reach recovery data and whether repeated reads triggered an alert |

### Scenario A — Permissions and event-based alerting

![Scenario A diagram showing broad permissions on the target bucket and temporary permissions used during controlled tests](./scenario-a-permissions.webp)

*The baseline identity could list, download, upload, and overwrite objects in the target bucket. Temporary permissions were granted for specific controlled tests.*

![Scenario A diagram showing the logging and alerting flow through CloudTrail, EventBridge, and SNS](./scenario-a-alerting.webp)

*CloudTrail recorded covered activity. EventBridge matched individual events against the alert rule, and SNS sent email notifications for matching events.*

### Scenario B — File protection and sequence-based alerting

![Scenario B diagram showing least privilege, restricted encryption settings, backup write protection, Versioning, and Object Lock](./scenario-b-protection.webp)

*The hardened configuration combined role-specific permissions, restricted configuration changes, protection against overwriting existing recovery copies, S3 Versioning, and Object Lock.*

![Scenario B diagram showing the alerting flow through CloudTrail, EventBridge, Lambda, DynamoDB, and SNS](./scenario-b-alerting.webp)

*EventBridge selected events for Lambda to evaluate. DynamoDB tracked state across invocations, and SNS sent an email when an alert condition was met.*

## Key findings

| Control or test | Observed result |
| --- | --- |
| SSE-C blocking | S3 rejected attempted writes using SSE-C in both tested configurations. |
| Object writes | An authorized write in Scenario A succeeded using the bucket's default SSE-S3 encryption. CloudTrail recorded the event, and an SNS email notification was received. |
| Read monitoring | CloudTrail recorded individual reads. The basic alerting rule did not email on isolated reads, while the volume-based rule tested in Scenario B sent an alert after six reads within five minutes. |
| Recovery access | The tested identities were denied access to the recovery buckets. In Scenario B, the dedicated recovery identity could read from its recovery bucket, and CloudTrail recorded that activity. |
| Deletion without versioning | After an object was deleted in Scenario A, the target bucket had no previous version to restore. |
| Recovery with S3 Versioning | After a controlled overwrite in Scenario B, we recovered the original version and verified its contents by comparing hashes. |
| Protection with S3 Object Lock | S3 rejected the attempt to delete the protected original version in Scenario B. |

## Conclusion

Blocking SSE-C prevented the specific encryption behavior we tested. Operations allowed by IAM, including ordinary writes, could still succeed. Least privilege restricted what each identity could do, CloudTrail and alerting made selected actions visible, and the hardened configuration preserved a version we could recover and verify.

## Scope and limitations

These results reflect the lab's policies, bucket settings, and alert rules. The read threshold was chosen for the lab and would need to be tuned against normal activity before production use.
## Technologies

Amazon S3 · AWS IAM · AWS CloudTrail · Amazon EventBridge · Amazon SNS
