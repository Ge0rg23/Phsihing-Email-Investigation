Incident Response and Containment

1. Objective

The objective of this stage is to recommend appropriate security actions to contain the phishing incident, protect affected employees and prevent further damage.

2. Incident Classification

- Incident type: Phishing
- Attack technique: Brand impersonation
- Suspected objective: Credential theft
- Suggested severity: Medium
- Incident status: Further investigation required
- Confirmed account compromise: None established

3. Containment

The following immediate actions are recommended:

- Notify the affected recipients.
- Remove or quarantine the suspicious email from employee mailboxes.
- Investigate and block confirmed malicious URLs and domains.
- Preserve email headers, attachments and relevant security logs.
- Escalate the incident to the appropriate security team.

4. Eradication

The following actions should be performed where applicable:

- Search for additional copies of the phishing email.
- Remove identified phishing messages.
- Review affected endpoints for suspicious activity.
- Identify and remove any confirmed malicious files.

5. Account Security and Recovery

The employee who clicked the suspicious URL requires further investigation.

Recommended actions include:

- Contacting the employee to determine whether credentials were submitted.
- Reviewing Microsoft Entra ID sign-in logs.
- Resetting the employee's password if credential exposure is suspected.
- Revoking active sessions where appropriate.
- Reviewing multifactor authentication settings.
- Monitoring the account for unusual activity.

6. Preventive Measures

To reduce the likelihood of similar incidents:

- Improve employee phishing awareness.
- Review email filtering policies.
- Implement or review Safe Links protection.
- Enforce multifactor authentication.
- Review email authentication enforcement.
- Encourage employees to report suspicious emails.

7. Escalation Criteria

The incident should be escalated to a higher severity if further investigation identifies:

- Credential submission.
- Unauthorised account access.
- Malware execution.
- Sensitive data exposure.
- Additional affected employees.

8. Investigation Limitations

This project uses a controlled phishing email and simulated organisational records.

The response actions described are recommendations. No real employee accounts, mailboxes or security systems were modified.

9. Conclusion

The investigation identified multiple indicators consistent with phishing.

The simulated delivery and click records demonstrate how an analyst can assess potential exposure and recommend appropriate containment measures.

Account compromise remains unconfirmed.

The incident should remain open until the affected account has been investigated and the recommended containment actions have been verified.

**Next stage:** Final incident report and case documentation.
