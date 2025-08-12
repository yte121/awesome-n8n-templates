# Slack API Compliance Mapping

This document maps Slack's API endpoints to common controls found in various security and privacy compliance frameworks. It is intended to help security professionals, auditors, and developers understand how to use the Slack API to gather evidence for compliance audits.

## NIST SP 800-53

Controls based on the National Institute of Standards and Technology Special Publication 800-53.

### AC-2: Account Management

This control requires the organization to manage user accounts, including establishing, activating, modifying, reviewing, disabling, and removing accounts.

| API Endpoint | Required Scope | Description |
| --- | --- | --- |
| `admin.users.list` | `admin.users:read` | Lists all users in an Enterprise Grid organization, allowing auditors to review all existing accounts. |
| `users.list` | `users:read` | Lists all users in a workspace (for non-Enterprise plans). |
| `admin.users.session.list` | `admin.users:read` | Lists active user sessions, useful for reviewing account activity. |
| `admin.users.setAdmin` | `admin.users:write` | Sets a user's role to Admin, relevant for auditing role modifications. |
| `admin.users.setOwner` | `admin.users:write` | Sets a user's role to Owner, relevant for auditing role modifications. |
| `admin.users.remove` | `admin.users:write` | Removes a user from a workspace, used to verify account removal. |
| `team.accessLogs` | `admin` | Provides access logs for the team, showing user sign-in activity. |

### AU-2: Audit Events

This control requires the organization to ensure that the actions of individual users can be uniquely traced to those users so they can be held accountable for their actions. The Audit Logs API is the primary source for this data.

| API Endpoint | Required Scope | Description |
| --- | --- | --- |
| `admin.audit.v1.getLogs` | `audit:read` | Fetches audit logs for the workspace, which include a wide variety of events like user logins, file downloads, channel creation, and app installations. This is the main endpoint for collecting audit evidence. |
| `team.accessLogs` | `admin` | Provides access logs, which can supplement audit data by showing user sign-ins, including IP address and user agent. |

### IA-2: Identification and Authentication

This control requires the organization to manage user identifiers and authenticators, including session management and password policies.

| API Endpoint | Required Scope | Description |
| --- | --- | --- |
| `admin.teams.settings.info` | `admin.teams:read` | Retrieves information about a workspace's settings, including authentication policies like required SSO, two-factor authentication (2FA), and password requirements. |
| `admin.auth.policy.getEntities` | `admin.auth.policy:read` | Retrieves the list of users or usergroups a particular authentication policy (like SSO) applies to. |
| `admin.users.session.reset` | `admin.users:write` | Allows an administrator to reset a user's session, which can be used to enforce re-authentication. |

### SC-7: Boundary Protection

This control requires the organization to monitor and control communications at the external boundaries of the system. In Slack, this relates to integrations with external services and shared channels.

| API Endpoint | Required Scope | Description |
| --- | --- | --- |
| `admin.apps.approved.list` | `admin.apps:read` | Lists all apps that are approved for installation in the workspace. |
| `admin.apps.restricted.list` | `admin.apps:read` | Lists all apps that are restricted from being installed. |
| `admin.conversations.getTeams` | `admin.conversations:read` | Retrieves a list of all external teams that a shared channel is connected to. |
| `admin.conversations.disconnectShared` | `admin.conversations:write` | Allows an administrator to disconnect a shared channel from an external workspace. |

### CM-6: Configuration Settings

This control requires the organization to establish and manage configuration settings for information systems.

| API Endpoint | Required Scope | Description |
| --- | --- | --- |
| `admin.teams.settings.info` | `admin.teams:read` | Provides a wide range of workspace settings, including file sharing policies, channel management permissions, and default channel settings. |
| `admin.conversations.setTeams` | `admin.conversations:write` | Sets the teams that can access a shared channel, allowing for configuration of cross-team collaboration. |

## ISO/IEC 27001:2022

Controls based on the ISO 27001:2022 standard's Annex A.

### A.5.15: Access Control & A.8.3: Information Access Restriction

These controls ensure that access to information and other associated assets is controlled based on business and information security requirements.

| API Endpoint | Required Scope | Description |
| --- | --- | --- |
| `admin.users.list` / `users.list` | `admin.users:read` / `users:read` | Review user roles and permissions to ensure access is appropriate. |
| `admin.conversations.getConversationPrefs` | `admin.conversations:read` | Check channel settings, such as who can post or invite new members. |
| `conversations.info` | `conversations:read` | Get information about a conversation, including if it is private or shared. |
| `admin.usergroups.list` | `admin.usergroups:read` | List user groups to audit how permissions are managed at scale. |

### A.8.12: Data Leakage Prevention

This control requires technical measures to be implemented to prevent the unauthorized disclosure of information.

| API Endpoint | Required Scope | Description |
| --- | --- | --- |
| `admin.dlp.v1.getPolicies` | `admin.dlp:read` | Retrieves the Data Loss Prevention (DLP) policies for the workspace, showing how the organization is configured to detect and block sensitive data. |
| `files.list` with `show_files_hidden_by_limit: true` | `files:read` | List files in the workspace and check their sharing status (e.g., `public_url_shared`) to identify potential data leaks. |
| `admin.teams.settings.info` | `admin.teams:read` | Check workspace settings related to file sharing and public link creation. |

### A.8.15: Logging

This control requires that logs of user activities, exceptions, faults, and information security events are produced, stored, protected, and regularly reviewed.

| API Endpoint | Required Scope | Description |
| --- | --- | --- |
| `admin.audit.v1.getLogs` | `audit:read` | The primary source for detailed activity logs within the Slack workspace. |
| `team.accessLogs` | `admin` | Provides logs of user sign-in events. |

## NIST Cybersecurity Framework (CSF) 2.0

Controls based on the NIST Cybersecurity Framework version 2.0. The CSF is structured around five core functions: Identify, Protect, Detect, Respond, and Recover.

### Protect (PR.AC): Identity Management, Authentication, and Access Control

This function focuses on limiting access to authorized users, processes, and devices.

| API Endpoint | Required Scope | Description |
| --- | --- | --- |
| `admin.teams.settings.info` | `admin.teams:read` | Check authentication settings like SSO, 2FA, and password policies. |
| `admin.users.list` / `users.list` | `admin.users:read` / `users:read` | Enumerate all users to review their roles and access levels. |
| `admin.apps.approved.list` | `admin.apps:read` | Review which third-party applications are authorized to connect to the workspace. |
| `conversations.info` | `conversations:read` | Check the membership and privacy status of individual channels. |

### Detect (DE.CM): Security Continuous Monitoring

This function involves monitoring to identify cybersecurity events and verify the effectiveness of protective measures.

| API Endpoint | Required Scope | Description |
| --- | --- | --- |
| `admin.audit.v1.getLogs` | `audit:read` | Provides the definitive source of activity logs for continuous monitoring of user actions, administrative changes, and security events. |
| `team.accessLogs` | `admin` | Monitor user sign-in activity to detect anomalous access patterns. |
| `admin.alerts.read` | `admin.alerts:read` | Read alerts about potential security issues in the workspace, such as suspicious logins or data exfiltration attempts. |

## SOC 2 (Trust Services Criteria)

Controls based on the AICPA's Trust Services Criteria (TSC), focusing on Security (Common Criteria), Availability, Confidentiality, and Privacy.

### CC6.1 & CC6.3: Logical Access Control & Prevention of Unauthorized Access

These criteria require that logical access to the system is restricted to authorized individuals and that systems are in place to prevent or detect unauthorized access.

| API Endpoint | Required Scope | Description |
| --- | --- | --- |
| `admin.teams.settings.info` | `admin.teams:read` | Verify authentication policies, including SSO, 2FA, and session duration. |
| `admin.users.list` / `users.list` | `admin.users:read` / `users:read` | Audit the list of all users and their assigned roles (Owner, Admin, Member, Guest). |
| `admin.usergroups.list` | `admin.usergroups:read` | Review user groups to ensure that permissions are logically grouped and assigned based on the principle of least privilege. |
| `admin.apps.approved.list` | `admin.apps:read` | Check which applications are authorized to access the environment. |

### CC7.2: Monitoring of System Components

This criterion requires that the system is monitored to detect changes that could impact the achievement of the entity's objectives and to detect anomalous behavior.

| API Endpoint | Required Scope | Description |
| --- | --- | --- |
| `admin.audit.v1.getLogs` | `audit:read` | Provides comprehensive logs for monitoring all significant activities, from user actions to administrative changes. |
| `team.accessLogs` | `admin` | Monitor for unusual or unauthorized login activity. |
| `admin.alerts.read` | `admin.alerts:read` | Programmatically access security-related alerts generated by Slack. |

### CC7.4: Change Management

This criterion requires that changes to the system are authorized, tested, and implemented in a controlled manner.

| API Endpoint | Required Scope | Description |
| --- | --- | --- |
| `admin.audit.v1.getLogs` | `audit:read` | Filter for `pref.team.changed` or `pref.channel.changed` events to audit changes to workspace and channel settings. Changes to user roles (`user_role_changed`) are also critical for change management review. |
| `admin.teams.settings.info` | `admin.teams:read` | Periodically fetch and compare snapshots of workspace settings to detect unauthorized changes. |
