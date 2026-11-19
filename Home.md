## AI Provider Anthropic

Connect Claude to Backdrop features that draft, summarize, or analyze content. Compatible Claude models can also interpret images and call tools.

## Set up Backdrop

1. Install and enable this module with AI and Key. [Backdrop module installation guide](https://backdropcms.org/user-guide/modules)
2. Create an API key in the Anthropic Console and configure billing for the account. Store the key as an Authentication key in Backdrop. Manage Backdrop keys at `admin/config/system/keys`.
3. Open **Configuration → AI → Settings → Providers** (`admin/config/ai/settings`). Select **Anthropic API Key** in the Anthropic settings and save.
4. Choose a provider and model for the relevant operation in **Default Models** (`admin/config/ai/settings/defaults`), or select the model in the module that uses it.

## Use and troubleshoot

Start with a text prompt in a feature that uses the AI module, such as asking for a short summary of a paragraph. Select a vision-capable Claude model to analyze an image. Tool calling and extended thinking depend on the selected model.

The adapter supports chat, text completions, and streaming chat. Claude models are discovered through the Anthropic Models API. Backdrop uses metadata and known model families to identify vision, thinking, and tool support. The separate embedding, image generation, speech, and moderation operations are unavailable through this adapter.

If the model list is empty, check the selected Key entry, API access, and Anthropic billing. If a model appears in the catalog but is missing from a feature, review its classification in **Model Capabilities** at `admin/config/ai/settings/capabilities/anthropic`. [Anthropic model documentation](https://docs.anthropic.com/en/docs/about/models/overview)
