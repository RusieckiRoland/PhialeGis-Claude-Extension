# PhialeGis desktop extension reviewer guide

Publisher: PhialeTech (https://phialetech.com). The desktop extension uses a self-contained .NET binary bridge over current-user-only local IPC. It requires a compatible PhialeGis Preview 49 or newer desktop application. The submitted candidate targets Windows x64 and uses the existing PhialeGis proprietary license. A macOS-compatible candidate requires further testing.

## Review with a disposable example project

1. Install the MCPB in Claude Desktop under Settings > Desktop app > Extensions > Manage > Advanced settings > Install Extension.
2. Launch one compatible instance of PhialeGis and open or create a sample project in a metre-based projected coordinate system, such as EPSG:2180.
3. Read the project and layers, create editable memory layers, add a 12 by 10 metre rectangle and point, and query their geometry.
4. Create a CAD measurement and undo the operation.
5. Apply a supported thematic representation and inspect the map.
6. Request deletion of a sample layer and deny the operation in the PhialeGis confirmation dialog. Check that the layer remains.
7. Save the project, close PhialeGis, and request a project read in Claude. Reopen PhialeGis and the same project and repeat the read.

A real Windows x64 Claude Desktop session verified these core operations against the previous candidate. The current candidate contains follow-up response-contract improvements. The shared sample demonstration is available at https://phialetech.com/assets/videos/gis/mcp-review-en.mp4. The screenshots in this package depict sample data and PhialeGis's local permission workflow.

The extension does not require credentials, a cloud service or tunnel. User-requested data is passed to the requesting AI client. Application permissions, including explicit confirmation for protected categories, are applied in PhialeGis.

Documentation: https://phialetech.com/en/docs/gis/
Privacy: https://phialetech.com/en/mcp/privacy/
Terms: https://phialetech.com/en/mcp/terms/
Support: https://phialetech.com/en/contact/