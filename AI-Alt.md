# AI Alt

Generates draft alt text for images with a vision-capable model.

1. Enable AI Alt with AI, Image Effects, and Image Effects Color Actions.
2. Open `admin/config/ai/ai-alt` and configure the model and instructions.
3. Grant **Generate AI alt text** (`access ai alt text generation`) to the
   roles that should see generation controls.
4. Generate text on a supported image field or file form. Review the result
   for the image’s purpose and context before saving.

If generation is missing, confirm the user permission and the image widget
or file form. If the model list is empty, configure a provider with vision.
Use [[AI Alt Bulk|AI-Alt-Bulk]] for existing global image alt text.

[Return to AI](Home)
