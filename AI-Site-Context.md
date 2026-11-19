# AI Site Context

Add a shared description of your site or guidance to supported AI prompts.

Enable AI Site Context and open `admin/config/ai/ai-site-context` with
`administer site configuration`. Set the global site context and review
the injection mode for each operation. Use **Full** for site context plus
behavioral instructions, **Prompt only** for site context, and **None** to
skip both.

If a feature omits the context, check its operation’s mode and whether the
integration disables injection. See the
[developer reference](https://github.com/backdrop-contrib/ai/blob/1.x-1.x/docs/site-context.md)
for passing operation hints.

[Return to AI](Home)
