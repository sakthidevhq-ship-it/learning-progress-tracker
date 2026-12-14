title:: Connectionist Temporal Classification: Labelling Unsegmented Sequence Data with Recurrent Neural Networks
type:: paper
state:: collected
source:: https://www.cs.toronto.edu/~graves/icml_2006.pdf
ingested:: [[2026-12-14]]
note:: CTC, the original paper. Needed to understand the free draft in the LLM-ASR speculative decoding PR (greedy CTC collapse of the encoder output) and the ASR side of work.
domain:: [[ML/Voice]]
topic:: [[ASR]]
complexity:: intermediate
size:: medium
concepts:: [[CTC]], [[Sequence Alignment]], [[Blank Token]], [[Greedy Decoding]]
prerequisites:: [[Neural Network Fundamentals]], [[ASR]]

## Summary
Graves, Fernandez, Gomez and Schmidhuber, ICML 2006. Trains a network to emit label sequences from unsegmented audio with no frame-level alignment: add a blank symbol and sum, with a forward-backward pass, over every frame alignment that collapses to the target (repeats merged, blanks removed). The basis of the CTC heads on modern speech encoders.

## Key Takeaways
- Greedy CTC decoding is cheap: take the most likely label per frame, merge repeats, drop blanks
- The model never has to know where each word starts; the loss sums over all alignments
- Each frame's output is predicted independently, so a CTC transcript lacks a language model's context. That makes it a good cheap draft but a weaker final transcript
