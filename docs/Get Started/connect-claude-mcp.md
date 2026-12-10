---
title: Connect Claude (MCP)
deprecated: false
hidden: false
metadata:
  robots: index
---
<Callout icon="🎉" theme="default">
  ### **CloudContactAI is now in the Claude Connectors Directory.** You can add it to Claude in a few clicks, with no URL to copy. [Open the CloudContactAI listing](https://claude.ai/directory/connectors/cloudcontactai).
</Callout>

# CloudContactAI for Claude

The CloudContactAI connector lets Claude work with your CloudContactAI account. Ask Claude to find a contact, build a list, draft and send an SMS or email campaign, check how a campaign performed, or look through your inbox, and it carries out the request using your account's data.

The connector is a remote [Model Context Protocol (MCP)](https://modelcontextprotocol.io) server. It works in Claude on the web, Claude Desktop, Claude mobile, and Claude Code.

| | |
|---|---|
| **Server URL** | `https://mcp.cloudcontactai.com/mcp/v1` |
| **Transport** | Streamable HTTP |
| **Authentication** | OAuth 2.1 (recommended) or a CloudContactAI API key |
| **Tools** | 47 (41 read-only, 6 that create or change data) |

> 📘 **Use the URL exactly as shown.** Do not add a trailing slash. `/mcp/v1/` returns a 404.

## What you can do

Here are some things you can ask Claude once the connector is added:

- "Find the contact with the phone number ending in 4821 and show me their message history."
- "Create a list called *March Open House* and add everyone who matches 'Garcia'."
- "How did last week's SMS campaigns perform? Which one had the most errors?"
- "Summarize my conversation with Maria Lopez and tell me what she asked for."
- "Which inbox conversations mention pricing?"
- "Draft an SMS campaign to my *VIP Customers* list reminding them of Saturday's sale."
- "Is my email domain verified in SES, and are any addresses on the suppression list?"

## Requirements

- A CloudContactAI account with at least one client (sub-account) you can sign in to.
- A Claude account. Adding a custom connector depends on your Claude plan and, on Team and Enterprise plans, your organization's settings. See Anthropic's guide to [custom connectors](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp).

## Connect Claude

### From the Claude Connectors Directory (recommended)

1. Open the [CloudContactAI listing](https://claude.ai/directory/connectors/cloudcontactai) in the Claude Connectors Directory. You can also open **Settings**, go to **Connectors**, and search for **CloudContactAI**.
2. Select **Connect**. A CloudContactAI sign-in page opens.
3. Sign in, choose the account and client you want Claude to use, and approve access.
4. In a Claude conversation, turn on the CloudContactAI connector.

You sign in with your CloudContactAI login and never handle an API key. You can disconnect at any time from the Connectors page.

<Callout icon="📘" theme="info">
  ### On Team and Enterprise plans, an organization Owner may need to add the connector before members can use it.
</Callout>

### Add it manually as a custom connector

If you can't use the directory, you can add the server yourself.

1. In Claude, open **Settings** and go to **Connectors**.
2. Choose **Add custom connector**.
3. Enter the name **CloudContactAI** and the URL `https://mcp.cloudcontactai.com/mcp/v1`, then add it.
4. Select **Connect** and sign in as above.

<Callout icon="📘" theme="info">
  ### Use the URL exactly as shown, with no trailing slash. `/mcp/v1/` returns a 404.
</Callout>

### Permissions (scopes)

When you approve access, Claude is granted one or both of these scopes:

| Scope | What it allows |
|---|---|
| `mcp:read` | Read-only tools: searching contacts, listing campaigns and messages, stats, billing usage, and SES deliverability reports. |
| `mcp:write` | Everything in `mcp:read`, plus the tools that create or change data: add or update a contact, create a contact list, add contacts to a list, and create SMS or email campaigns. |

If you grant only `mcp:read`, Claude can look at your data but cannot change it.

## Connect with an API key

Use an API key for clients that cannot complete an OAuth sign-in, such as scripts and some command-line tools. Create a key from your account settings (see [Create an API Key](https://developer.cloudcontactai.com/docs/introduction)), then send it as a bearer token.

**Claude Code**

```bash
claude mcp add --transport http cloudcontactai https://mcp.cloudcontactai.com/mcp/v1 \
  --header "Authorization: Bearer <API_KEY>"
```

**Other MCP clients that accept a URL and headers**

```json
{
  "mcpServers": {
    "cloudcontactai": {
      "url": "https://mcp.cloudcontactai.com/mcp/v1",
      "headers": { "Authorization": "Bearer <API_KEY>" }
    }
  }
}
```

Optionally send an `X-Timezone: <IANA zone>` header, for example `America/Los_Angeles`, so tools that work with dates use your timezone.

> 🚧 **Keep your API key private.** Anyone with the key can act on your account. Revoke a key from your account settings if it is exposed.

## How it behaves

- **Your account only.** Claude can see and act only on the account and client you signed in to. The connector takes your identity from your sign-in, not from anything typed into a conversation.
- **Campaigns are never sent without approval.** `create_sms_campaign` and `create_email_campaign` first return a preview and create nothing. They send only when called again with `confirmed: true`, which Claude does only after you approve the preview. Review the message, recipients, and schedule before you approve.
- **Updates overwrite.** `update_contact` replaces a contact's current values with the ones provided. It requires the contact ID and both names, and changes phone, email, notes, and opt-out settings only when they are included.
- **Adding a contact never edits an existing one.** `add_contact` creates a new contact. If a contact with the same first and last name already exists, it returns that contact unchanged. Use `update_contact` to change a contact.
- **Rate limit.** Each connection is limited to 60 tool calls per minute. Calls over the limit return a `429` response with a `Retry-After` header.
- **Logging.** CloudContactAI records metadata about each call (which tool ran, when, and whether it succeeded). It does not log the arguments Claude sent, the results returned, or your tokens.

## Tools

Every tool has a title and is marked read-only or as a tool that changes data, so Claude can ask for your confirmation before it runs the ones that change data. Tools marked **Writes** need the `mcp:write` scope.

### Contacts and lists

| Tool | What it does |
|---|---|
| `search_contacts` | Search contacts by name, email, or phone. |
| `add_contact` | **Writes.** Create a contact. If one with the same first and last name exists, returns it unchanged. |
| `update_contact` | **Writes.** Update an existing contact by ID. Overwrites the values provided. |
| `list_contact_lists` | List your contact lists, paginated. |
| `get_contact_list_details` | Get a list's name, type, and size. |
| `get_contact_list_contacts` | Get up to 20 contacts from a list, with phone numbers. |
| `search_contact_lists_by_contact` | Find the lists a contact belongs to. |
| `create_contact_list` | **Writes.** Create a list, optionally with existing contacts or new ones. |
| `add_contacts_to_list` | **Writes.** Add existing contacts to a list by ID. |

### Campaigns

| Tool | What it does |
|---|---|
| `list_sms_campaigns` | List recent SMS campaigns with performance metrics. |
| `list_email_campaigns` | List recent email campaigns with performance metrics. |
| `get_sms_campaign_stats` | Message status counts for one SMS campaign. |
| `get_email_campaign_stats` | Message status counts for one email campaign. |
| `get_short_link_stats` | Click performance for short links. |
| `create_sms_campaign` | **Writes.** Create an SMS campaign. Returns a preview until confirmed. |
| `create_email_campaign` | **Writes.** Create an email campaign. Returns a preview until confirmed. |

Campaign messages support personalization tags written as `${firstName}`, `${lastName}`, `${phone}`, and `${email}`, plus `${today}`, `${now}`, and `${time}`. Email campaigns also support `${unsubscribeLink}`. Custom contact fields work as `${fieldName}`.

### Messages and inbox

| Tool | What it does |
|---|---|
| `list_sms_messages` | List outgoing SMS messages, paginated. |
| `list_email_messages` | List outgoing email messages, paginated. |
| `get_sms_message_details` | Full details of one SMS: status, recipient, body, delivery info, errors. |
| `get_email_message_details` | Full details of one email: status, recipient, subject, opens, clicks, errors. |
| `search_sms_messages_by_contact` | All SMS messages sent to one contact. |
| `search_email_messages_by_contact` | All email messages sent to one contact. |
| `get_conversation_thread` | The full two-way message history with one contact. |
| `summarize_conversation` | Fetch a contact's history so Claude can summarize it and suggest a next step. |
| `list_inbox_conversations` | List inbox conversations with recent replies from contacts. |
| `search_conversations` | Search SMS messages by meaning rather than exact words. |

### Stats and billing

| Tool | What it does |
|---|---|
| `get_sms_stats` | Total sent, errors, incoming, pending, and segments for a date range. |
| `get_sms_daily_stats` | SMS stats per day. |
| `get_email_stats` | Email performance summary for a date range. |
| `get_billing_usage` | Usage for the current billing period: sent, received, and overage charges. |
| `get_current_date` | The current date, time, and day of the week. |

### Email deliverability (Amazon SES)

These read-only tools report on the email sending setup behind your account.

| Tool | What it does |
|---|---|
| `ses_get_account` | Sending status, limits, and enforcement details. |
| `ses_list_email_identities` | Verified domains and email addresses. |
| `ses_get_email_identity` | Verification status, DKIM, and Mail-From settings for one identity. |
| `ses_get_email_address_insights` | Validate one email address without sending to it. |
| `ses_list_suppressed_destinations` | Addresses on the suppression list. |
| `ses_get_suppressed_destination` | Details for one suppressed address. |
| `ses_get_message_insights` | Delivery events for one sent message. |
| `ses_batch_get_metric_data` | Batch SES metric data. |
| `ses_list_recommendations` | Recommendations for improving deliverability. |
| `ses_get_dedicated_ips` | Dedicated IP addresses on the account. |
| `ses_get_blacklist_reports` | Blacklists that your dedicated IPs appear on. |
| `ses_get_domain_statistics_report` | Inbox placement and engagement rates for a domain. |
| `ses_list_domain_deliverability_campaigns` | Deliverability data for campaigns that used a domain. |
| `ses_get_domain_deliverability_campaign` | Deliverability data for one campaign. |
| `ses_list_deliverability_test_reports` | Inbox placement test reports. |
| `ses_get_deliverability_test_report` | Results of one inbox placement test. |

## Troubleshooting

| Problem | What to try |
|---|---|
| Claude says it can't connect, or you get a 404. | Check the URL is exactly `https://mcp.cloudcontactai.com/mcp/v1` with no trailing slash. |
| You get a `401`. | Your sign-in or API key is missing, expired, or revoked. Disconnect and reconnect the connector, or create a new API key. |
| Claude can read data but can't create or change it. | The connection was granted only `mcp:read`. Disconnect and reconnect, and approve write access. |
| You get a `429`. | You went over 60 tool calls in a minute. Wait for the `Retry-After` time and try again. |
| Claude can't find a contact or message. | The connector only sees the account and client you signed in to. Check you chose the right one. |

## Privacy and support

- **Privacy policy:** [https://cloudcontactai.com/cloud-contact-ai-privacy-policy/](https://cloudcontactai.com/cloud-contact-ai-privacy-policy/)
- **Terms:** [https://cloudcontactai.com/terms-and-conditions/](https://cloudcontactai.com/terms-and-conditions/)
- **Support:** [support@cloudcontactai.com](mailto:support@cloudcontactai.com)
- **Website -&#x20;**[https://cloudcontactai.com/claude/](https://cloudcontactai.com/claude/ "https://cloudcontactai.com/claude/")

When you use the connector, Claude reads the CloudContactAI data needed to answer your request, such as contact details and message history, and Anthropic handles that data under its own terms and privacy policy. Only connect an account whose data you are comfortable sharing with Claude.