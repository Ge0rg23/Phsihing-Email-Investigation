URL Click Investigation

1. Objective

The objective of this investigation is to determine whether recipients interacted with the suspicious URL and assess the potential impact of the phishing email.

2. Investigation Tools

In a real SOC environment, the following tools can be used:

- Microsoft Defender XDR
- Microsoft Safe Links
- Proxy and web filtering logs
- Endpoint detection and response logs
- Microsoft Entra ID sign-in logs

3. Simulated Click Results

| Recipient | Click Recorded | Action |
|---|---|---|
| victim1@example-corp.com | Yes | Allowed |
| victim2@example-corp.com | No | No click recorded |
| victim3@example-corp.com | No | Email quarantined |
| victim4@example-corp.com | No | Delivery failed |

4. Analysis

The simulated records indicate that victim1 clicked the suspicious URL and that the click was allowed.

This creates a potential risk of:

- Credential theft
- Account compromise
- Unauthorised access
- Exposure to malicious content

However, clicking a suspicious link does not automatically mean that an account has been compromised.

No evidence of credential submission or successful account compromise has been established.

5. Recommended Response

1. Contact the affected employee to establish whether credentials were entered.
2. Review the employee's sign-in logs for suspicious activity.
3. Investigate endpoint and browser activity.
4. Reset the employee's password and revoke active sessions if credential exposure is suspected.
5. Remove the suspicious email from affected mailboxes.
6. Block confirmed malicious indicators.

6. Evidence Limitations

All click records used in this investigation are simulated.

No live Microsoft Defender XDR, Safe Links or employee activity logs were accessed.

The absence of a recorded click does not guarantee that a recipient did not interact with the email.

7. Conclusion

The simulated investigation identified one recipient who interacted with the suspicious URL.

The recipient requires further investigation to determine whether sensitive information was exposed.

Incident status: Potential compromise — further investigation required.

Next stage: Incident response and containment.
