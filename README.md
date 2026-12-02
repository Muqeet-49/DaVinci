# Agent Shelf Simulator

A prototype for the DaVinci Commerce PM case. It shows item 1 of the memo working on three fictional Ridgeline waterproof shells:
1. Facts are pulled out of sample reviews and service tickets, and each shows its source.
2. Ridgeline approves or rejects each fact.
3. The page shows which comparison gaps the facts fill.
4. The approved facts are published as a feed entry, page markup and a Poppy file.
5. A test agent answers eight shopper questions before and after the change, and the page reports the found and recommended rates.

Everything is in one file, `index.html`. It has no build step and no login.

## Open it locally
Double-click `index.html`. It works offline; the fonts fall back to system fonts.

## Host it on GitHub Pages (free, public link)
1. Create a new public repository on GitHub, for example `agent-shelf-simulator`.
2. Choose **Add file → Upload files**, upload `index.html` (and this README), then commit.
3. Go to **Settings → Pages**. Under "Build and deployment", set Source to **Deploy from a branch**, Branch to **main** and the folder to **/(root)**, then save.
4. After a minute or two the page is live at `https://<your-username>.github.io/agent-shelf-simulator/`. Open it in a private window to check it works with no login.

Alternative: drag the folder onto https://app.netlify.com/drop for an instant link.

## The saved test run
The numbers in Steps 1 and 5 come from a real model run that is saved inside the file, in this tag near the bottom of `index.html`:

```html
<script id="saved-results" type="application/json">...</script>
```

To replace it with a new run:
1. Open the page, go to **Step 5 → Run the test yourself**, and run the test. Use the built-in Claude model when the page is opened inside Claude, or the Anthropic API with your own key.
2. Click **Copy results JSON**.
3. Paste the JSON between the tags in place of what's there. Replace every `<` inside the JSON with `<`. Normally there are none.

If the tag contains `null`, the page shows "No saved run yet" instead of any numbers.

## What is simulated
- Ridgeline Outdoor, all products, rival brands, reviews and service tickets are fictional.
- Fact extraction is pre-computed for the demo. In the product, an extraction model proposes these facts.
- The shopping agent is a general AI model given a test catalog. It is not connected to ChatGPT, Gemini or Muse.
- Accuracy is checked by an automated grader. The memo's version uses two human reviewers on a sample.
- The browsing-agent access check is simulated.
- The feed field names are illustrative, and the Poppy file is simplified.

## How the test stays fair
- The prompt is the same in both conditions, and product order is shuffled on every run.
- The rival jackets have rich data from the start, and it never changes.
- The only difference between "before" and "after" is Ridgeline's own data, which gains its approved facts.
- Failed runs are shown and excluded, never hidden.
