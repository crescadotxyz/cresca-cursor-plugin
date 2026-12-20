# Cresca for Cursor

Send transactional email from Cursor. This plugin connects Cursor's agent to the hosted Cresca MCP server (`https://mcp.cresca.xyz/mcp`), so it can send email from your own verified domain, check delivery, manage templates and images, and add contacts.

## What's inside

- `mcp.json`: the Cresca MCP server, hosted. Nothing runs on your machine.
- No API key in this repo. Cursor opens a Cresca sign-in page the first time the server connects.

## Before you start

1. Create a free Cresca account at https://www.cresca.xyz.
2. Verify your sending domain and add a sender address.

## Tools

16 tools in five groups:

- **Send:** `send_email`, `send_batch_emails`
- **Track:** `get_emails`, `update_scheduled_email`, `cancel_email`
- **Templates:** `create_template`, `get_templates`, `update_template`, `publish_template`, `delete_template`
- **Images:** `list_images`, `get_image`, `upload_image`, `delete_image`
- **Contacts and help:** `add_contacts`, `about_cresca`

## Try asking

- "Send a test of the password-reset template to me@example.com."
- "Did the order confirmation we sent an hour ago get delivered?"
- "Draft a template called trial-ending and show it to me before publishing."

Sending email can't be undone, so the agent should show you the recipient and content first.

## Prefer an API key?

Add the server by hand in `~/.cursor/mcp.json` with an `Authorization: Bearer <your key>` header. See https://www.cresca.xyz/cursor.

## Links

- Setup guide: https://www.cresca.xyz/cursor
- MCP server docs: https://www.cresca.xyz/mcp
- Support: https://www.cresca.xyz/contact

## License

MIT
