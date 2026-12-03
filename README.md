# Codefinger-Style Ransomware Investigation in Amazon S3

**Team capstone project · AWS cloud security · Detection and recovery**

We built an AWS lab to investigate a Codefinger-style ransomware scenario involving compromised credentials and Amazon S3. We compared two configurations to see which actions were possible with the permissions granted, which actions generated alerts, and what recovery options remained. The investigation focused on server-side encryption with customer-provided keys (SSE-C), IAM permissions, and the separation of backup access.

## My contribution

I configured the AWS lab infrastructure, including S3 buckets and IAM policies for both scenarios. I configured CloudTrail to capture management activity and S3 data events, set up EventBridge rules and SNS email notifications, and analyzed the resulting logs and alerts. I also documented the findings and their implications for prevention, detection, and recovery.

The simulation was a team effort. A teammate primarily ran the AWS CLI actions, which I correlated with CloudTrail events and SNS notifications.

## Lab scenarios

| Scenario | Configuration | What we evaluated |
| --- | --- | --- |
| A · Excessive permissions | Broad permissions on the target bucket and no versioning on that bucket | The impact of allowed writes and deletes, and whether those actions were visible in the logs |
| B · Hardened environment | Least-privilege permissions and a separate identity for recovery access | Whether the tested identity could reach recovery data and whether repeated reads triggered an alert |

## Key findings

| Control or test | Observed result |
| --- | --- |
| SSE-C blocking | S3 rejected attempted writes using SSE-C in both tested configurations. |
| Object writes | An authorized write in Scenario A succeeded using the bucket's default SSE-S3 encryption. CloudTrail recorded the event, and an SNS email notification was received. |
| Read monitoring | CloudTrail recorded individual reads. The basic alerting rule did not email on isolated reads, while the volume-based rule tested in Scenario B sent an alert after six reads within five minutes. |
| Recovery access | The tested identities were denied access to the recovery buckets. In Scenario B, the dedicated recovery identity could read from its recovery bucket, and CloudTrail recorded that activity. |
| Deletion without versioning | After an object was deleted in Scenario A, the target bucket had no previous version to restore. |

## Conclusion

Blocking SSE-C prevented the specific encryption behavior we tested. Operations allowed by IAM, including ordinary writes, could still succeed. The lab showed how layered controls address different parts of the risk: least privilege limits what an identity can do, CloudTrail and alerting make selected actions visible, and separately controlled recovery data provides a recovery option.

## Scope and limitations

These results reflect the lab's policies, bucket settings, and alert rules. The read threshold was chosen for the lab and would need to be tuned against normal activity before production use.

## Technologies

Amazon S3 · AWS IAM · AWS CloudTrail · Amazon EventBridge · Amazon SNS
