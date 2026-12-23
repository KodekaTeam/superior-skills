# File lifecycle

Follow the original and derivatives from submission through processing, preview, delivery and deletion. For direct storage uploads, check both the grant and the resulting stored object.

- Authorize the operation and bind storage identity to the intended owner. Generate storage names. Keep user filenames as display data.
- Limit accepted formats to the business need. Compare extension, declared type and actual parsed content. Bound bytes, decoded dimensions, expansion and processing time where applicable.
- Keep pending objects private and outside executable locations. Restrict worker privileges. Use isolated conversion or scanning when warranted. Bind approval to the exact processed object version.
- Publish only after required checks succeed. Handle timeout, rejection and replacement without exposing pending content. Apply access and retention rules to thumbnails, originals and failed jobs.
- Serve with appropriate content type and disposition. Recheck read access at the enforcement point and account for cached copies or temporary links.

Verify with harmless fixtures for valid, mismatched and over-limit submissions, interrupted processing and unauthorized reads. Check storage state and cleanup as well as the HTTP result.

Reference: [OWASP File Upload](https://cheatsheetseries.owasp.org/cheatsheets/File_Upload_Cheat_Sheet.html).
