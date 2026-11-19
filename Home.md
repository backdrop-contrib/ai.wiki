## AI

AI supplies the provider connections, default models, and shared APIs used by
Backdrop’s AI modules. Start here to connect a provider, then enable the
features you want.

## Set up a provider

1. Install AI and [Key](https://backdropcms.org/project/key) using the official
   [Backdrop CMS instructions](https://backdropcms.org/user-guide/modules).
   AI requires PHP 8.2 or later.
2. Install and enable the separate provider module for your chosen service.
   Create a Key entry if the service needs credentials.
3. Open **Configuration → AI → Settings** (`admin/config/ai/settings`).
   Enable the provider under **Providers**, select its key if applicable, and
   save.
4. Under **Default Models**, select models for the operations you plan to use.
5. Enable [[AI Explorer|AI-Explorer]] to try a short chat prompt or another
   operation before configuring a feature module.

## Manage models and diagnose requests

- If a model is missing, check whether the provider is enabled and whether it
  exposes a model for that operation. Review **Model Capabilities** at
  `admin/config/ai/settings/capabilities`. Choose **Configure** by a provider and
  use **Override** to replace automatic assignments for a capability.
- The **Model catalog** tab at `admin/config/ai/settings/catalog` manages the
  optional synced model and pricing metadata. Provider support still determines
  which operations can run.
- Check credentials and the selected model after a failed request. With API
  logging enabled, inspect **AI Logs** at `admin/reports/ai`, which requires
  `access site reports`. Consider [[AI Privacy|AI-Privacy]] before logging
  request and response content.

## Included modules

- Images and editorial work: [[AI Alt|AI-Alt]], [[AI Alt Bulk|AI-Alt-Bulk]],
  [[AI CKEditor|AI-CKEditor]], [[AI Content|AI-Content]], [[AI Translate|AI-Translate]]
- Testing and diagnostics: [[AI Dblog|AI-Dblog]], [[AI Devel|AI-Devel]],
  [[AI Explorer|AI-Explorer]]
- Policies and monitoring: [[AI Guardrails|AI-Guardrails]], [[AI Moderation|AI-Moderation]],
  [[AI Privacy|AI-Privacy]], [[AI Rate Limit|AI-Rate-Limit]],
  [[AI Site Context|AI-Site-Context]], [[AI Usage|AI-Usage]]
- Tools and integrations: [[AI Tools|AI-Tools]], [[AI Alt Tools|AI-Alt-Tools]],
  [[AI Paragraphs Tools|AI-Paragraphs-Tools]], [[AI Webform Tools|AI-Webform-Tools]],
  [[AI MCP|AI-MCP]]
- Migration: [[AI Upgrade|AI-Upgrade]]

See [[AI Example Provider|AI-Example-Provider]] for a developer starter example
and the [repository documentation](https://github.com/backdrop-contrib/ai/tree/1.x-1.x/docs)
for provider architecture.
