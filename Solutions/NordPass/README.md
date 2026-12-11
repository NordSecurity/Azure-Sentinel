# NordPass Integration with Microsoft Sentinel

## Overview
This solution lets you monitor your organization’s user activities and track security incidents from NordPass’ Activity Log.

The benefits of this integration:
- **Enhanced Security Monitoring:** Detect unauthorized access and security risks.
- **Automated Threat Detection:** Receive real-time alerts on suspicious activities.
- **Centralized Activity Logging:** Maintain a comprehensive audit trail of user activities.

## Resources Created
Once you install the solution and connect the data connector, the following resources will be created:

<details>
<summary><strong>Data Connector</strong></summary>
The <strong>NordPass (Serverless)</strong> data connector is run by Microsoft Sentinel and synchronizes activity between NordPass and Microsoft Sentinel. No Azure Function is needed.
</details>

<details>
<summary><strong>Custom Table</strong></summary>
A <strong>Log Analytics Table</strong> named <code>NordPassActivityLogs_CL</code> will be created to store synchronized activity events from NordPass. This table serves as the central repository for all collected log data.
</details>

<details>
<summary><strong>Analytic Rules</strong></summary>
Multiple <strong>Analytic Rules</strong> will be created to facilitate incident escalation, allowing security teams to respond to threats proactively. 

These rules include:
- Users declining invites
- Domain or member data found in a breach
- Bulk deletion of items
- Deleted users items were reassigned
- Invites, suspensions, and deletions by Owners or Admins
- Revoking tokens
- Failed login attempts by users
- Users exporting their vault

These rules help automate security monitoring, creating actionable insights for your organization.
</details>

## Requirements
To deploy this integration, ensure you have the following:
- [NordPass Enterprise plan](https://nordpass.com/plans/business/).
- [Token for Microsoft Sentinel integration](https://support.nordpass.com/hc/en-us/articles/31972037289873)
- [Microsoft Azure](https://azure.microsoft.com/free).
- [Microsoft Sentinel](https://azure.microsoft.com/products/microsoft-sentinel/)

## Installation
1. In Microsoft Sentinel, open **Content hub**, find **NordPass** and select **Install**.
2. Open **Data connectors** > **NordPass (Serverless)** > **Open connector page**.
3. Select your API region, enter the API token and select **Connect**.

## Post-Deployment Configuration
Once you’ve deployed the solution, follow these steps to finalize the integration:
1. **Verify Data Ingestion:** Check that NordPass logs appear in the `NordPassActivityLogs_CL` table in Microsoft Sentinel.
2. **Configure Analytic Rules:** Adjust thresholds and settings for alerts based on your security needs.
3. **Test Incident Response:** Trigger test events to ensure the analytic rules are working as expected.

## Upgrading from version 3.x
The Azure Function connector is deprecated. To move to the new connector:
1. Update the NordPass solution in **Content hub** and connect **NordPass (Serverless)**.
2. Update the NordPass analytic rules from **Analytics** > **Rule templates**. They now use the `NordPassActivityLogs_CL` table.
3. Stop the NordPass Function App. Until it is stopped, events are stored in both tables.

## Support & Troubleshooting
If you encounter issues during deployment or need assistance, please use the resources below:
- **NordPass Support:** [Contact Support](https://support.nordpass.com/hc/en-us/requests/new)
- **Microsoft Azure Documentation:** [Azure Sentinel Documentation](https://docs.microsoft.com/azure/sentinel/)
