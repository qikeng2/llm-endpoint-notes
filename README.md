# Is your API relay serving the model it claims?

If an app or API relay returns plausible answers, the model name in the menu or request is only a label. The replies may come from another version, a sibling in the family, or whatever sits behind an alias. No single check proves identity; a few recorded observations show whether behavior stays consistent.

## 1. Save the model list

Before sending prompts, record the endpoint URL, API format, requested model ID or deployment alias, date, and the model IDs the endpoint lists. A public catalog does not guarantee generation access; some gateways allow generation without one. Keep any HTTP status from failed requests.

## 2. Send the same prompts in fresh chats

Use a fixed set of short prompts that ask for a long sequence of numbers. Send each as written in a separate fresh chat with the same model and settings, so earlier turns stay out of the conversation. Note any project instructions that still apply.

## 3. Compare response fingerprints

Which numbers a model picks, how often it repeats them, and where they appear act as a rough fingerprint. Paste the full reply from the model's message, in order. Don't sort it or let the model write code for the list; a truncated answer or long preamble may leave too few usable integers, so retry. A match is a similarity ranking, not a certificate: related versions can trade places, and a private fine-tune or unlisted model may resemble a known entry.

## 4. Keep a baseline and retest

Log the model label, settings, usable reply count, leading candidates, and the reference library's update date. Retest with the same prompts and settings. One swap between close candidates carries little weight; a different family repeatedly near the top across several complete runs is worth checking against routing settings and request logs.

## A free check in the browser

[AI Model Tester](https://aimodeltester.com/) compares chat replies with known model fingerprints in your browser. It provides three prompts and ranks the closest matches from your pasted replies; manual scoring needs no API key. If you already have an endpoint and API key, its API tester collects replies for fingerprint comparison. Treat a ranking as a lead, not proof.

The author maintains AI Model Tester.
