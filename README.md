Hi, I'm Naren, a security engineer in Bengaluru.

In my own time I look for vulnerabilities in open-source software, mostly AI coding agents,
MCP servers and the tools security teams run. I report them privately to the maintainers and
will link each advisory here once it is published.

### Published security reports

- **SimpleSAMLphp saml2**: XPath-transform denial of service, credited as a reporter on
  [CVE-2026-49289](https://github.com/advisories/GHSA-5cjr-mxj5-wmrx) (GHSA-5cjr-mxj5-wmrx).
- **Starship**: reduced-trust `git for-each-ref` still ran a program from another user's
  repository, an incomplete fix of an earlier advisory
  ([GHSA-pm3v-fg6w-qmc6](https://github.com/starship/starship/security/advisories/GHSA-pm3v-fg6w-qmc6)).
- **SiYuan**: export previews could retain executable document attributes
  ([GHSA-88v2-68vc-83xp](https://github.com/siyuan-note/siyuan/security/advisories/GHSA-88v2-68vc-83xp)).
- **jsonata**: code execution through the transform operator
  ([GHSA-3x2j-862j-x779](https://github.com/jsonata-js/jsonata/security/advisories/GHSA-3x2j-862j-x779)).
- **gptme**: the `GPTME_SANDBOX` sandbox was not applied to `background: true` shell jobs, fixed in 0.38.0
  ([GHSA-vp49-9q4f-jmw4](https://github.com/gptme/gptme/security/advisories/GHSA-vp49-9q4f-jmw4)).
- **ha-mcp** (Home Assistant MCP server): reported a bug in how service names were checked
  before dispatch. The maintainers fixed it in
  [#3149](https://github.com/homeassistant-ai/ha-mcp/pull/3149) and credited the report.

### Open-source work

- **OWASP Cheat Sheet Series**: a section for the AI Agent Security Cheat Sheet on running Git
  in workspaces that an agent or an untrusted repository controls
  ([#3022](https://github.com/OWASP/CheatSheetSeries/pull/3022), merged).
- **Semgrep rules**: extending the postMessage origin-validation rule to cover
  `window.onmessage` handlers
  ([#4154](https://github.com/semgrep/semgrep-rules/pull/4154), in review).
- **GitHub Advisory Database**: affected-package data for Eclipse Theia CVE-2026-19884
  ([#11413](https://github.com/github/advisory-database/pull/11413)) and Hermes Agent
  CVE-2026-71963 ([#11414](https://github.com/github/advisory-database/pull/11414)), both in review.

### Background

B.Tech in Computer Science (Cyber Security), Amrita Vishwa Vidyapeetham. CompTIA Security+.
My day-to-day work is detection engineering, cloud security and web/API testing.
