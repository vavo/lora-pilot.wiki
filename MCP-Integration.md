MCP lets a compatible assistant inspect selected parts of your LoRA Pilot workspace. Start with a single dataset and read access. The service is disabled by default.

## Connect a client

1. Open **Settings → MCP** as the workspace owner. Set or enter the ControlPilot password. Confirm the public HTTPS address. On main use **Connection diagnostics → Check setup** if the address looks wrong.
2. Name the connection, review its permissions and select the dataset or runs to share. Choose **Create connection**. A connection with no selected datasets can return an empty list even when the workspace contains images.
3. Use the setup instructions for your client. The copied configuration contains a private bearer token. Store it in the client's credential settings. Never paste it into a public issue or include it in the URL.
4. If available, choose **Test public connection**. Reconnect the client and try the read-only request below.

> Call `workspace_status`, list the datasets I shared and review caption coverage on the orange robot dataset. Leave the files unchanged.

Expect only granted records. The GPU field can be unknown. Check the Dashboard before scheduling GPU work.

## What can the assistant do?

| Goal | Access |
| --- | --- |
| Review dataset counts, installed models or run summaries | Relevant read grants and selected records |
| Start a managed SDXL quick test, compare a checkpoint or export an experiment | Deployment checks, specific write grants and an approved plan or matching owner policy |
| Edit captions, install weights, run shell commands or generate arbitrary images | Use TagPilot, Models, a terminal or ComfyUI directly |

For a timed-out write, check the existing operation before retrying with the same request ID. Rotating a token invalidates the old credential. Review the grants when changing which runs the client should see.

[v2.6 connection guide](https://github.com/vavo/lora-pilot/blob/v2.6/docs/configuration/mcp.md#enable-read-access) · [Client setup on main](https://github.com/vavo/lora-pilot/blob/730c1eac2e10c1f2fc25960f0bcc4b94988c4d63/docs/configuration/mcp.md#enable-read-access) · [Permissions](https://github.com/vavo/lora-pilot/blob/730c1eac2e10c1f2fc25960f0bcc4b94988c4d63/docs/configuration/mcp.md#choose-permissions) · [Execution limits](https://github.com/vavo/lora-pilot/blob/730c1eac2e10c1f2fc25960f0bcc4b94988c4d63/docs/configuration/mcp.md#execution-release-gates-and-limits)

---

_Source check · 14 December 2026 · [v2.6](https://github.com/vavo/lora-pilot/releases/tag/v2.6) and [main at 730c1ea](https://github.com/vavo/lora-pilot/commit/730c1eac2e10c1f2fc25960f0bcc4b94988c4d63)_
