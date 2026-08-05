# Build a Transformer from Scratch with PyTorch

An executable, beginner-friendly notebook that builds a decoder-only Transformer language model from first principles. It uses public-domain Shakespeare text and PyTorch tensor operations—without `nn.Transformer` or `nn.MultiheadAttention`.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/byte-pixel/transformer-from-scratch-pytorch/blob/main/transformer_from_scratch.ipynb)

## What you will build

- A character-level tokenizer and train/validation pipeline
- Token and positional embeddings
- Scaled dot-product causal self-attention
- Multi-head attention, feed-forward networks, residual connections, and layer normalization
- A complete decoder-only Transformer
- A training and evaluation loop
- Autoregressive text generation

## Run it

Click the Colab badge, optionally select **Runtime → Change runtime type → T4 GPU**, and run the cells from top to bottom. The default configuration is intentionally small enough for a guided learning session. No local setup or private data is required.

## Requirements

Google Colab already includes the needed packages. For local use, install Python 3.10+ and PyTorch, then run the notebook with Jupyter.

## Data and attribution

The notebook downloads Andrej Karpathy's `tinyshakespeare` dataset, derived from public-domain works of William Shakespeare: <https://raw.githubusercontent.com/karpathy/char-rnn/master/data/tinyshakespeare/input.txt>.

## License

MIT. See [LICENSE](LICENSE).
