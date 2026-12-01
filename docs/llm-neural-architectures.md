# A visual guide to LLM neural architectures

_A concise guide to the major neural-network designs used for language models, with representative research papers._

---

## 🧭 Architecture, model, and weights

An **architecture** is the network's design: the arrangement of layers and the
operations they perform. A **model** is a particular set of learned weights
and configuration using that design. Training learns the weights; fine-tuning
continues learning from an existing set of weights. The original Transformer
introduced an attention-based encoder-decoder architecture, while later models
used encoder-only, decoder-only, and other variations.[^1]

The diagram shows the main Transformer layouts. The arrows indicate information
flow, not every connection inside each layer.

```mermaid
flowchart LR
    accTitle: Transformer Language Model Layouts
    accDescr: Three common Transformer layouts: bidirectional encoder-only representation, causal decoder-only next-token generation, and encoder-decoder sequence transformation.

    subgraph encoder_only["Encoder-only"]
        enc_tokens[Input tokens] --> enc_attention[Bidirectional self-attention blocks]
        enc_attention --> enc_output[Contextual representations]
    end

    subgraph decoder_only["Decoder-only"]
        dec_tokens[Input tokens] --> dec_attention[Causal self-attention blocks]
        dec_attention --> dec_next[Next-token distribution]
        dec_next --> dec_append[Append generated token]
        dec_append --> dec_attention
    end

    subgraph encoder_decoder["Encoder-decoder"]
        seq_input[Input sequence] --> seq_encoder[Bidirectional encoder]
        seq_encoder --> seq_context[Encoded context]
        seq_context --> seq_decoder[Causal decoder with cross-attention]
        seq_decoder --> seq_output[Generated output sequence]
    end
```

## 🏗️ The Transformer building blocks

A Transformer block typically combines **self-attention** with a
position-wise feed-forward network, with residual connections and
normalization. In self-attention, each token forms query, key, and value
vectors; queries compare against keys to decide which values to combine.
Multiple attention heads learn different relationships in parallel. Positional
information helps the network distinguish token order.[^1]

The attention mask determines which tokens can use which other tokens:

| Mask | Information available | Typical use |
| --- | --- | --- |
| Bidirectional | A token can attend to tokens on either side | Encoder representations |
| Causal | A token can attend only to itself and earlier tokens | Autoregressive generation |
| Cross-attention | Decoder tokens can attend to encoder outputs | Input-to-output sequence tasks |

These are high-level patterns: real models may change normalization, position
encoding, attention, or feed-forward layers while keeping the same broad
family.

## 🧱 Main Transformer families

| Family | Shape and training behavior | Good fit | Representative model |
| --- | --- | --- | --- |
| Encoder-only | Reads input bidirectionally and produces contextual representations; commonly pretrained by predicting masked tokens | Classification, retrieval embeddings, and understanding tasks | BERT[^2] |
| Decoder-only | Uses causal attention and predicts the next token repeatedly to generate a sequence | Text completion, chat, and general-purpose generation | GPT-3[^3] |
| Encoder-decoder | Encodes the input bidirectionally, then generates output tokens with a causal decoder that can attend to the encoded input | Translation, summarization, and other input-to-output tasks | T5[^4] |

These families are not rankings. The best fit depends on the task, available
training data, serving setup, and the particular model's training and
fine-tuning.

## ⚙️ Common scaling variations

**Dense versus mixture-of-experts.** In a dense Transformer, each token passes
through the same feed-forward sublayer. A **mixture-of-experts (MoE)** layer
uses a router to send each token to a subset of expert feed-forward networks.
This can increase the model's total parameter count without activating every
expert for every token; it adds routing and serving complexity. Switch
Transformers and Mixtral are examples of sparse MoE designs.[^5][^6]

**Attention efficiency.** Standard multi-head attention has separate key and
value projections for each head. Multi-query and grouped-query attention share
key/value projections across multiple query heads, reducing the key/value
cache used during autoregressive inference. Grouped-query attention is one
example of changing a Transformer component without changing the model into a
different top-level family.[^9]

## 🔀 Alternatives to the standard Transformer

Some language models use sequence-modeling designs that are not standard
Transformers:

| Design | Core idea | Representative work |
| --- | --- | --- |
| Selective state-space model | Maintains a recurrent state and selectively updates it from the input; designed for efficient long-sequence processing | Mamba[^7] |
| Recurrent formulation with parallel training | Uses a recurrent, RNN-like formulation for inference while allowing parallelizable training | RWKV[^8] |

These designs are not simply Transformer layers with different learned
weights: they change how information is processed across a sequence. Hybrid
models can combine attention with other sequence components.

## 🔁 From text to generated tokens

For a decoder-only language model, generation is an iterative prediction
process. The model receives token IDs, processes them through its layers, and
returns a probability distribution for the next token. A decoding rule chooses
a token, which is appended to the context for the next step.[^3]

```mermaid
flowchart LR
    accTitle: Autoregressive Token Generation
    accDescr: Text is tokenized, processed by a causal language model, and converted into one next token at a time until a stop condition is reached.

    prompt[Prompt tokens] --> model[Causal model with learned weights]
    model --> distribution[Next-token probabilities]
    distribution --> choice[Choose next token]
    choice --> stop{Stop token or limit?}
    stop -->|No| append[Append token to context]
    append --> model
    stop -->|Yes| output[Return generated text]
```

## 🧠 How this relates to Alita

Alita's current `TinyLLM` is not a neural Transformer. Its text generator
stores unigram and bigram counts, and its optional classifier stores
feature/label counts. `myBrainLLM.dat` serializes those counts and memory
records; it does not contain Transformer layers or neural-network weights.
Connecting Alita to a pretrained model would use that model's supported
weights/runtime separately from TinyLLM's persistence.

## 📚 References

[^1]: Vaswani, A. et al. (2017). "Attention Is All You Need." *NeurIPS*. https://arxiv.org/abs/1706.03762

[^2]: Devlin, J. et al. (2018). "BERT: Pre-training of Deep Bidirectional Transformers for Language Understanding." https://arxiv.org/abs/1810.04805

[^3]: Brown, T. B. et al. (2020). "Language Models are Few-Shot Learners." *NeurIPS*. https://arxiv.org/abs/2005.14165

[^4]: Raffel, C. et al. (2020). "Exploring the Limits of Transfer Learning with a Unified Text-to-Text Transformer." *Journal of Machine Learning Research*. https://arxiv.org/abs/1910.10683

[^5]: Fedus, W. et al. (2021). "Switch Transformers: Scaling to Trillion Parameter Models with Simple and Efficient Sparsity." https://arxiv.org/abs/2101.03961

[^6]: Jiang, A. Q. et al. (2024). "Mixtral of Experts." https://arxiv.org/abs/2401.04088

[^7]: Gu, A. and Dao, T. (2023). "Mamba: Linear-Time Sequence Modeling with Selective State Spaces." https://arxiv.org/abs/2312.00752

[^8]: Peng, B. et al. (2023). "RWKV: Reinventing RNNs for the Transformer Era." https://arxiv.org/abs/2305.13048

[^9]: Ainslie, J. et al. (2023). "GQA: Training Generalized Multi-Query Transformer Models from Multi-Head Checkpoints." https://arxiv.org/abs/2305.13245
