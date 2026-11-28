# Workspace Guidelines: Local Skills & MCP Catalog Integration

Whenever executing tasks, solving problems, or selecting tools and methodologies, the agent must reference and utilize the user's local curated repositories located at:
`C:\Users\Acer\Desktop\My carrer\skills and tool\`

## 1. Primary Knowledge & Skills Source: VoltAgent Awesome Agent Skills
* **Path:** `C:\Users\Acer\Desktop\My carrer\skills and tool\awesome-agent-skills\README.md`
* **Rule:** Before solving complex domain tasks (e.g., enterprise strategy, software design, advanced testing, cloud architectures, data workflows), consult this catalog for official skills and methodologies (e.g., McKinsey Consultant MECE framework, Amazon Working Backwards, Tesla First Principles, TestMu AI testing patterns, Supabase/Neon data best practices).

## 2. Primary Tool & Integration Source: Awesome MCP Servers
* **Path:** `C:\Users\Acer\Desktop\My carrer\skills and tool\MCP\MCP\README.md`
* **Rule:** When the user needs to connect to external systems, databases, APIs, or browsers (e.g., Playwright, PostgreSQL, MySQL, Google Drive, Notion, GitHub), look up the exact production-ready MCP server implementation from this local catalog and configure it in `C:\Users\Acer\.gemini\config\mcp_config.json`.