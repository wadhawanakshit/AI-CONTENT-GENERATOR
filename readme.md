# ✍️ AI Content Generator

Week 2 internship project · WeIntern Pvt Ltd · Artificial Intelligence

Generate blog posts, social media captions, text summaries, product descriptions and emails from a topic, a tone and a length, using the Google Gemini API. Regenerate for a fresh take or refine the result with plain-language instructions.

## Features
- **5 content types:** Blog Post, Social Media Caption, Text Summary, Product Description, Email
- **Inputs:** topic (or text to summarize), tone (7 options), length (Short / Medium / Long), plus optional audience, keywords and caption platform
- **Regenerate** (a clearly different version) and **Refine** (custom instruction or quick buttons: Shorter, Longer, More casual, Add call to action)
- **Copy-to-clipboard** button and download as a `.md` file
- **Word count, character count and reading time**, with platform limit checks (X/Twitter 280, Instagram 2,200, LinkedIn 3,000)
- **Error handling:** empty/too short/too long input, missing or invalid key, retired model, rate limits (auto-retry), timeouts, no internet, safety-blocked or empty responses, truncated output
- Session history tab
- Documented prompt templates, see [`prompt_templates.md`](prompt_templates.md)

## API key setup (free)
1. Go to https://aistudio.google.com/apikey, sign in and click **Create API key**.
2. Give the key to the notebook in one of these ways:
   - **Colab (recommended):** 🔑 Secrets in the left sidebar → *Add new secret* → name `GEMINI_API_KEY` → paste the key → switch on *Notebook access*.
   - **Locally:** set an environment variable, e.g. `export GEMINI_API_KEY=your-key` (see `.env.example`).
   - Or just run the key cell and paste it when asked (input is hidden).

> ⚠️ Never hard-code your key or commit it to GitHub. `.gitignore` already excludes `.env`.

## Run it in Google Colab
1. Open `AI_Content_Generator.ipynb` in Colab.
2. Add your key (above) and choose **Runtime → Run all**.
3. The app appears under Step 7.

## Run it locally
```bash
pip install -r requirements.txt
export GEMINI_API_KEY=your-key
jupyter notebook AI_Content_Generator.ipynb
```

## Models
The default model is `gemini-3.5-flash-lite` (free tier). Google retires models from time to time. If you see a "model wasn't found" message, run the `list_models()` helper in Step 4 and change the `MODEL` variable.

## How it works
1. The form values are validated (`validate_inputs`).
2. `build_prompt` fills the template for the chosen content type.
3. `call_gemini` sends the system prompt and the prompt to the Gemini REST API with retry and error handling.
4. The result is shown with counts and saved as a file.
5. **Regenerate** re-sends the prompt plus the previous text asking for a different version. **Refine** sends the current draft plus your instruction.

The content engine (Step 5) is independent of the UI, so it can be reused from plain Python or another front end. To use a different AI provider, write a new function with the same signature as `call_gemini`.

## Sample outputs
Run Step 6 of the notebook to generate samples for 4 different topics into `sample_outputs/` (blog post, caption, summary, product description).

## Repo contents
- `AI_Content_Generator.ipynb`: the project
- `prompt_templates.md`: every prompt documented
- `sample_outputs/`: generated samples (created by Step 6)
- `requirements.txt`, `.gitignore`, `.env.example`

## Limitations
- Output quality depends on the model, so always review before publishing.
- The free tier has rate limits and daily quotas.
- The model can occasionally state wrong facts. The prompts tell it not to invent facts, but this can't be guaranteed.
