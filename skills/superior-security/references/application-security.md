# Data entering interpreters

Trace untrusted input through storage and reuse to its final consumer. Stored values and third-party responses still need safe handling. Check the framework's actual rendering mode.

- Prefer text rendering and automatic escaping. For markup that must be rich, use a maintained sanitizer configured for the allowed content. Keep sanitized content in its intended context.
- Distinguish HTML text, attributes, URL destinations and script contexts. Validate allowed URL schemes and destinations separately. Avoid dynamic executable contexts and raw HTML escape hatches.
- Use structured APIs for process arguments and parameterized database values. Map structural choices to fixed application-owned options. Keep authorization separate from syntax validation.

Check that legitimate punctuation and international text survive rendering and that untrusted text stays inert in previews, administrative views and exports. Verify the rendered result, including client updates.

Reference: [OWASP XSS Prevention](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html).
