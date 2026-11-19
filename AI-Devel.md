# AI Devel

Adds AI-generated sample content to the Devel Generate workflow.

Enable AI Devel, Devel, and Devel Generate. Open **AI Content Generator**
(`admin/config/ai/ai-devel`) with `administer site configuration`. Configure
the generation settings, then request a small amount of sample content on a
development site. The Bee command is `bee generate-content-gpt`. Use
`bee help generate-content-gpt` to see options.

If nothing is generated, check which content types were selected and confirm
that the configured chat model responds.

[Return to AI](Home)
