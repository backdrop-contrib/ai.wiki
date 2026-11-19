# AI Tools

AI Tools registers functions that agents and other integrations can ask a
model to use. Install AI Tools with AI and configure a model that supports
tool calling.

Open **Tool Explorer** at `admin/config/ai/tool-explorer` with
`administer site configuration` to inspect registered tools. When AI
Explorer is enabled, the tool explorer is available there as a tab. Enable
tools on the integration that uses them, such as an individual AI agent.

If a tool is missing, check whether its defining module is enabled and
whether the caller allows the tool. For custom modules, see
[ai_tools.api.php](https://github.com/backdrop-contrib/ai/blob/1.x-1.x/modules/ai_tools/ai_tools.api.php).

[Return to AI](Home)
