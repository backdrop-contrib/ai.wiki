# AI Guardrails

Checks text at supported points before or after an AI call. Rules can block
or redact matching text according to their configured action.

Enable AI Guardrails. With `administer site configuration`, open
`admin/config/ai/ai-guardrails`, turn on **Enable guardrails**, and review
individual rules, phases, and actions. To add an explicit match, use
**Manage custom guardrails**. Test your chosen rule with approved sample
content in the feature that will use it.

If a rule has no effect, check its input or output phase, enabled state, and
any per-operation overrides. [[AI Site Context|AI-Site-Context]] provides
instructions to the model. Guardrails run configured checks in the
application.

[Return to AI](Home)
