# ODSP VPN

A workspace area for optional VPN connectivity associated with deployments or VTV applications. VPN support is an application and infrastructure concern; the ODSP protocol does not require a VPN.

## Possible scope

- Document supported tunnel providers and connection configuration.
- Integrate with an established VPN client or platform API where appropriate.
- Describe connection lifecycle, failure handling, and user-visible status.
- Keep tunnel credentials and private configuration outside source control.

There is no VPN implementation or provider choice in this directory today. Any future work should state which application owns the integration and how it behaves when no tunnel is configured.
