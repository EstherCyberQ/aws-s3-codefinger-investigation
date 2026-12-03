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

| Area | What we observed |
| --- | --- |
| SSE-C protection | With SSE-C blocking active, S3 rejected the tested writes using customer-provided keys. In a separate controlled test with temporarily expanded permissions, the team reproduced the Codefinger-style behavior. The object remained stored, but its contents were inaccessible without the correct key. |
| Ordinary writes and Lifecycle | Authorized writes could still modify objects using SSE-S3. The controlled Lifecycle test also showed that permission to administer Lifecycle could affect object availability. |
| Separation of duties | In Scenario B, the work identity could read from the hardened bucket, but its attempts to write there or access recovery data were denied. The dedicated backup identity could read objects and add new recovery copies. A conditional write control rejected the tested attempt to overwrite an existing recovery copy. |
| Recovery without versioning | After a deletion in Scenario A, the unversioned bucket had no previous version to restore. |
| Recovery with Versioning | After a controlled overwrite in Scenario B, we recovered the original version and verified its contents by comparing hashes. |
| Protection with Object Lock | S3 rejected the attempt to delete the protected original version in Scenario B. |

## Detection and monitoring coverage

I correlated CloudTrail events with EventBridge processing and SNS notifications. In Scenario A, the alerting rule matched individual events. In Scenario B, the pipeline used Lambda and DynamoDB to track sequences across events.

Six reads within five minutes triggered an email in Scenario B. Isolated reads and routine backup activity were recorded without generating the same alert. This let us evaluate which activities were visible in the logs and which warranted notification.

We also identified a monitoring gap. CLI requests with invalid credentials were rejected, but we found neither corresponding events nor email alerts in the monitoring path tested.

## Incident response and recovery

The team documented containment actions including deactivating exposed keys, blocking the compromised identity, removing the unwanted Lifecycle rule, and preserving evidence. The recovery tests used available copies and previous object versions. Screenshots, logs, and hash comparisons supported the recovery findings.

## Conclusion

The lab showed how IAM, S3 protection settings, detection, and recovery address different parts of the same incident. SSE-C blocking constrained one encryption technique. Separate permissions limited access to recovery data, while Versioning and Object Lock helped preserve a recoverable copy.

## Scope and limitations

The results apply to the identities, bucket settings, and operations tested in the lab. The six-read threshold was chosen for the experiment and would need to be tuned against normal activity before production use. The CLI authentication tests also showed that alert coverage depends on whether the relevant events reach the detection pipeline.
