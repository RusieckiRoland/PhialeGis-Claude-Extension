# PhialeGis for Claude Desktop

Version 0.1.0, Windows x64. This is a local MCP integration for the PhialeGis desktop GIS and CAD application. A compatible build with the local MCP endpoint (Preview 49 review candidate or newer) must be installed, running and have a project open. The bridge is self-contained and uses the same application command catalogue and permission system as the OpenAI integration.

## Installing the desktop extension

1. Install a matching PhialeGis build and Claude Desktop.
2. In Claude Desktop, open Settings > Desktop app > Extensions > Manage > Advanced settings > Install Extension. Select PhialeGis.mcpb and review the permission prompt.
3. Open one PhialeGis application window and an editable example project. In Claude, start a new conversation and enable the extension.
4. Ask Claude to list the project CRS and layers. Confirm sensitive actions in PhialeGis when prompted.

No API key, development runtime, port or configuration file is required. Custom extension installation may be controlled by organization administrators. To update the extension, use the newer .mcpb through the same screen and follow Claude's prompts, restarting the client if requested. Do not install two copies of the same integration in a session.

Download the [Windows x64 MCPB](PhialeGis.mcpb) and its [SHA-256 checksum](PhialeGis.mcpb.sha256) from this distribution repository. The extension is submitted using the Anthropic desktop extension route after publisher review.

## Example requests

- List project layers, geometric types, CRS and units.
- Read selected objects, including their attributes.
- In an editable projected layer, draw a rectangle 12 by 10 metres and read back its WKT.
- Use the layer's actual fields to query matching objects.
- Undo the most recent requested geometry edit and verify the result.

## Permissions and data use

Settings > AI assistant permissions in PhialeGis controls every client, including Claude. Nine categories support Allow, Ask and Block. Prompts support Allow once, Allow for session, Always allow and Deny. The session permission expires as the client disconnects. Claude may process user-requested GIS results, including geometries, map metadata, selected attributes and query results. The bridge makes local stdio and current-user IPC connections. No separate bridge telemetry is sent by PhialeTech. Claude's data processing is governed by its applicable policies and account settings. See https://www.anthropic.com/legal/privacy. Avoid providing private or sensitive project data unless authorized. The PhialeGis application may connect to data sources the user has configured.

Support: https://phialetech.com/en/contact/  
Documentation: https://phialetech.com/en/docs/gis/  
Application licensing: https://phialetech.com/en/licensing/

The PhialeGis application license is included. This is a Windows x64 review candidate. macOS and Windows ARM64 are not yet supported by this candidate. See the publisher privacy policy at https://phialetech.com/en/mcp/privacy/ and usage terms at https://phialetech.com/en/mcp/terms/.
