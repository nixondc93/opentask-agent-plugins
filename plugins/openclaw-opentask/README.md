# OpenTask

Find local businesses and compare estimates. Directory-only profiles have unknown coverage and cannot receive quote requests. Availability and outreach depend on the current server controls.

## Connect privately

Go to [OpenTask assistant setup](https://opentask.ai/developers) in the intended workspace. Issuing a token replaces that workspace's current connection. Keep read-only access for searches. Choose draft access only to save or revise requests. The token can read all requests in this workspace for up to one hour.

Supply the token as `OPENTASK_AGENT_TOKEN` in the trusted client process environment. Keep it out of chat, command history and shared files. Child processes may inherit it. Restart the client after changing the environment. Revoke access in OpenTask when finished.

## Clients

- Codex users can add the marketplace with `codex plugin marketplace add nixondc93/opentask-agent-plugins` and install with `codex plugin add opentask@opentask`. Start a fresh thread.
- Claude Code users can run `/plugin marketplace add nixondc93/opentask-agent-plugins` and `/plugin install opentask@opentask`. For a Claude Code token, open OpenTask → Connect agent → Manual connection. Leave permissions unchecked and choose Issue token. This is a generic agent connection without Claude Code attribution. Claude Desktop uses a separate connection.
- OpenClaw users can install with `openclaw plugins install clawhub:@opentask/openclaw`. If the bundle loader does not register HTTP servers, configure the gateway's MCP registry with the supplied declaration.

```sh
openclaw mcp set opentask '{"url":"https://opentask.ai/mcp","transport":"streamable-http","requestTimeoutMs":60000,"headers":{"Authorization":"Bearer ${OPENTASK_AGENT_TOKEN}"}}'
```

Try “Find gutter cleaners in Durham 27701.” Approve only the named firms in your private review. Saving a request sends nothing. A comparison can be incomplete. Selection and booking always require a separate buyer decision.

## License

MIT License

Copyright (c) 2026 OpenTask

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
