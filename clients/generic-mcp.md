# Other MCP clients

**Compatibility:** A client is compatible with VediSMM 0.10.0 only if it implements remote Streamable HTTP MCP and the MCP OAuth authorization-code flow with PKCE/S256. A client without both capabilities is **not compatible with VediSMM 0.10.0**.

## Prerequisites

Before continuing, verify those two capabilities in the client's current official documentation. A generic MCP configuration format does not exist, so use only fields that the client itself documents.

## Connect

Enter these values in the client's remote MCP setup:

- Name: `vedismm`
- Transport: Streamable HTTP
- URL: `https://mcp.vedismm.ru/mcp`
- Authentication: MCP OAuth with browser authorization and PKCE/S256

Start the client's documented connect or authenticate action and finish the OAuth flow in the browser. If the client asks for an unsupported credential field instead of launching MCP OAuth, stop: it is not compatible with VediSMM 0.10.0.

If the client supports Agent Skills, install the complete [canonical `social-publishing` skill directory](../plugins/vedismm/skills/social-publishing/SKILL.md), including its references. Otherwise, load the [standalone skill](../dist/social-publishing.md) as client instructions. Do not recreate the workflow in client configuration.

## Smoke test

For audience reports, authorize `analytics:read` via OAuth. For calendar readiness, authorize `calendar:read` through the VediSMM OAuth flow. The linked canonical skill includes the CSV preview and the browser confirmation steps.

> Show my VediSMM projects and their versions. Do not publish.

For connection or tool failures, use [canonical troubleshooting](../plugins/vedismm/skills/social-publishing/references/troubleshooting.md).

**Agency accounts.** Sign in as an agency when the browser opens. If your client lets you specify scopes, request `agency:read` and add `agency:write` only when you need to send invitations or revoke access. After reviewing the consent screen, ask the client to list your agency invitations and client links. See the [agency workflow](../README.md#agency-accounts) for management tools. For delegated content also request `agency:content` and operation scopes after the owner enables integrations. Pass the selected client_id and access_id as agency_client_id and agency_access_id for every delegated tool.

For VK community posts with photos, review the optional `vk_message_button` in the draft and preflight before confirming.

## Official sources

Verified: 2026-08-25.

- [MCP Streamable HTTP transport](https://modelcontextprotocol.io/specification/2026-07-28/basic/transports)
- [MCP OAuth authorization and PKCE](https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization)
