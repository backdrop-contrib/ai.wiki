# AI Translate

Create AI-assisted node translations in Backdrop’s node translation sets.

1. Enable AI Translate, Locale, and Content Translation.
2. Enable at least two languages and turn on translation for the content type.
3. At `admin/config/ai/ai-translate`, choose a chat model. Configuration
   requires `administer ai translate`.
4. With `use ai translate` and the required content access, open the node’s
   **AI Translate** tab and choose a target language. Review the translated
   text when the batch completes.

If the tab is missing, check content-type translation settings, the node’s
language, and permissions. CLI integrations can use `bee ai-translate-node`
or `bee ai-translate-bulk`. See the
[module README](https://github.com/backdrop-contrib/ai/blob/1.x-1.x/modules/ai_translate/README.md)
for supported fields.

[Return to AI](Home)
