# AI Privacy

Control AI processing in integrations that check the privacy policy. You
can also redact request and response content from future AI log entries.

Enable AI Privacy and open `admin/config/ai/ai-privacy` with
`administer site configuration`. Review external processing, denied roles,
field exclusions, and **Redact prompt and response content from AI logs**.
Use the **AI Privacy** fieldset on a content type’s edit form to control that
type or exclude fields from supported extraction.

If content is still sent from a custom feature, check that it calls the
privacy API with the relevant entity context. If older log entries still
contain content, review retention. The redaction setting applies when the
entry is written.

[Return to AI](Home)
