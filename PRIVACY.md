Privacy Policy

Last updated: June 29, 2026

This privacy policy describes how the Whoop MCP-Server (the "App") handles your data.
The App is a personal, locally-run integration that connects your own Whoop account to an
MCP-compatible client (such as Claude Desktop).

Who this applies to

The App is operated by the individual who installed and runs it on their own computer. It is
not a hosted service and has no other users.

What data the App accesses

After you authorize it via Whoop's OAuth 2.0 login, the App can read the following data from
your Whoop account, using the scopes you grant:


Basic profile (name, email, user ID)
Body measurements (height, weight, max heart rate)
Physiological cycles, recovery, sleep, and workout data


The App only reads data. It never modifies or deletes anything in your Whoop account.

How data is stored


OAuth access and refresh tokens are stored locally on your own computer at
~/.whoop_mcp/tokens.json, with file permissions restricted to your user account.
No Whoop data is permanently stored by the App. Health data is fetched on demand from the
Whoop API and passed directly to your local MCP client.


How data is shared


The App communicates only with the official Whoop API (api.prod.whoop.com).
No data is sent to the App's author or to any third party, analytics service, or external
server.


Data retention and deletion


You can delete the stored tokens at any time by removing the file ~/.whoop_mcp/tokens.json.
You can revoke the App's access entirely from your Whoop account settings or via the Whoop
Developer Dashboard.


Contact

For questions about this policy, contact the operator of this App at the email address
associated with the installation.
