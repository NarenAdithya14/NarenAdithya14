Hi, I'm Naren, a security engineer in Bengaluru.

In my own time I look for vulnerabilities in open-source software, mostly AI coding agents,
MCP servers and the tools security teams run. I report them privately to the maintainers and
will link each advisory here once it is published.

### Open-source work

- **OWASP Cheat Sheet Series**: a section for the AI Agent Security Cheat Sheet on running Git
  in workspaces that an agent or an untrusted repository controls
  ([#3022](https://github.com/OWASP/CheatSheetSeries/pull/3022), in review).
- **Semgrep rules**: extending the postMessage origin-validation rule to cover
  `window.onmessage` handlers
  ([#4154](https://github.com/semgrep/semgrep-rules/pull/4154), in review).
- **GitHub Advisory Database**: affected-package data for Eclipse Theia CVE-2026-19884
  ([#11413](https://github.com/github/advisory-database/pull/11413)) and Hermes Agent
  CVE-2026-71963 ([#11414](https://github.com/github/advisory-database/pull/11414)), both in review.
- **ha-mcp** (Home Assistant MCP server): reported a bug in how service names were checked
  before dispatch. The maintainers fixed it in
  [#3149](https://github.com/homeassistant-ai/ha-mcp/pull/3149) and credited the report.

### Background

B.Tech in Computer Science (Cyber Security), Amrita Vishwa Vidyapeetham. CompTIA Security+.
My day-to-day work is detection engineering, cloud security and web/API testing.
