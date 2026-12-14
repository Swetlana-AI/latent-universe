# The Latent Universe

Explore word embeddings, context vectors and a neural network in 3D. Train on your own text, rewind learning and compare cosine similarity in your browser.

[Open The Latent Universe](https://swetlana-ai.github.io/latent-universe/) · [Explore the companion app](https://swetlana-ai.github.io/tiny-mind/)

![The Latent Universe in the browser after 14 training passes](preview.png)

## First experiment

Will words that play similar grammatical roles move together during training?

1. Open **Grammar garden** and turn off **POS**. Train for a few passes, then search for `fox`.
2. Turn the colors back on. They come from manually assigned labels that the model never sees during training.
3. Choose **Fix axes** and rewind. This holds the projection, center and scale constant while the learned vectors change.

Drag to rotate. Scroll or pinch to zoom. Select a point to see its closest neighbors.

- **Word space** projects each 8-dimensional token embedding into 3D.
- **Context space** projects the 12 hidden activations for a pair of adjacent tokens. Above 12,000 distinct pairs, the map and pair search use 12,000 evenly spaced entries in first-seen order. Training still includes every pair.
- **Network** traces the selected pair through the hidden layer to the top predictions.

The map uses principal component analysis (PCA). The displayed percentage is the share of variation visible along the three axes. Neighbor rankings use cosine similarity in the original dimensions. A nearby point can have a very different meaning, especially for rare words.

## Bring your own corpus

Paste text or import a UTF-8 `.txt` or `.md` file. Open **Change text**, choose a capacity and select **Use this text**. Both limits apply. The app rejects oversized input without truncation.

| Capacity | Total tokens | Distinct tokens |
| --- | ---: | ---: |
| Standard | 12,000 | 2,500 |
| Large | 50,000 | 5,000 |
| Experimental | 100,000 | 10,000 |

Text is limited to 1.2 million UTF-16 code units. The tokenizer lowercases text and separates punctuation. Every line starts a new sequence. Markdown syntax counts as text.

Try **+1 pass** to measure training time on your device. Each example scores the entire vocabulary, so doubling both text length and vocabulary roughly quadruples the scoring work. Pausing discards an unfinished pass. The history slider revisits completed passes. Reloading clears the session.

## Under the hood

A small feedforward neural language model learns from scratch with two input tokens, eight embedding dimensions per token, 12 tanh units and a softmax output. It trains by stochastic gradient descent for up to 60 passes with seed 72. Reported loss uses up to 512 examples from the training set. It measures fit to that text, not generalization.

## Run locally

Open `index.html` in a modern browser. All model code is inline JavaScript. No build step, API key or server is required. The app processes imported text locally. Keep private datasets out of the public repository.

Made by [Swetlana AI](https://swetlanaai.com/).
