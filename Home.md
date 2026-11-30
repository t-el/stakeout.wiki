Would an MCP server be useful so agents can request security audits and retrieve findings directly?



MCP could be useful if findings come back as stable, typed records: commit SHA, file and line range, severity/CWE, evidence, and the scanner/model version. I’d start with read-only list/get tools so an agent can inspect and discuss findings without being able to rewrite the code it just audited. If you add remediation later, keep patching as a separate capability and run the same CI checks against the patch; a second model saying “looks fixed” isn’t verification. For diff-based review, showing the relevant callers and authorization path alongside changed lines could help catch bugs whose cause sits outside the diff.


 One thing to watch with diff-based review: a lot of the real security bugs aren't in the lines that changed. A new endpoint can look fine on its own while the permission check it relied on lives somewhere the diff never shows.

I'd give it the callers and the auth path for anything it flags or clears, and track how often people dismiss its findings. If most get waved away, they'll stop reading it. 