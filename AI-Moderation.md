# AI Moderation

Evaluate configured content targets using a chat model and a policy profile.
Moderators review verdicts and content in the moderation interface.

Enable AI Moderation and grant **Administer AI Moderation**
(`access ai moderation`). Open `admin/config/ai/ai-moderation`. Add a profile
with a policy, model, score thresholds, and a provider-failure action.
Assign the profile to a content target. Start with **Log only** to review
the verdicts. In **Enforce** mode a blocking verdict can cause built-in
node or comment content to be saved unpublished.

Use **Review queue** and **Reported content** to inspect verdicts. If an
expected verdict is missing, check the target, whether allow verdicts are
stored, and whether the submitting role can bypass enforcement.

[Return to AI](Home)
