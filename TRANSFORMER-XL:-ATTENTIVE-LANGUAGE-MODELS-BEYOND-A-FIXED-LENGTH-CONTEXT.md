[TRANSFORMER-XL](https://arxiv.org/abs/1901.02860)
# ABSTRACT

Transformer networks have a potential of learning longer-term dependency, but
are limited by a fixed-length context in the setting of language modeling. As a
solution, we propose a novel neural architecture, Transformer-XL, that enables
Transformer to learn dependency beyond a fixed length without disrupting temporal coherence. Concretely, it consists of a segment-level recurrence mechanism
and a novel positional encoding scheme. Our method not only enables capturing
longer-term dependency, but also resolves the problem of context fragmentation.
As a result, Transformer-XL learns dependency that is about 80% longer than
RNNs and 450% longer than vanilla Transformers, achieves better performance on
both short and long sequences, and is up to 1,800+ times faster than vanilla Transformer during evaluation. Additionally, we improve the state-of-the-art (SoTA)
results of bpc/perplexity from 1.06 to 0.99 on enwiki8, from 1.13 to 1.08 on text8,
from 20.5 to 18.3 on WikiText-103, from 23.7 to 21.8 on One Billion Word, and
from 55.3 to 54.5 on Penn Treebank (without finetuning). Our code, pretrained
models, and hyperparameters are available in both Tensorflow and PyTorch1
.

# 1 INTRODUCTION

Language modeling is among the important problems that require modeling long-term dependency,
with successful applications such as unsupervised pretraining (Peters et al., 2018; Devlin et al.,
2018). However, it has been a challenge to equip neural networks with the capability to model
long-term dependency in sequential data. Recurrent neural networks (RNNs), in particular Long
Short-Term Memory (LSTM) networks (Hochreiter & Schmidhuber, 1997), have been a standard
solution to language modeling and obtained strong results on multiple benchmarks. Despite the
wide adaption, RNNs are difficult to optimize due to gradient vanishing and explosion (Hochreiter
et al., 2001), and the introduction of gating in LSTMs and the gradient clipping technique (Graves,
2013; Pascanu et al., 2012) might not be sufficient to fully address this issue. Empirically, previous
work has found that LSTM language models use 200 context words on average (Khandelwal et al.,
2018), indicating room for further improvement.
On the other hand, the direct connections between long-distance word pairs baked in attention mechanisms might ease optimization and enable the learning of long-term dependency (Bahdanau et al.,
2014; Vaswani et al., 2017). Recently, Al-Rfou et al. (2018) designed a set of auxiliary losses to
train deep Transformer networks for character-level language modeling, which outperform LSTMs
by a large margin. Despite the success, the LM training in Al-Rfou et al. (2018) is performed on
separated fixed-length segments of a few hundred characters, without any information flow across
segments. As a consequence of the fixed context length, the model cannot capture any longer-term
dependency beyond the predefined context length. In addition, the fixed-length segments are created
by selecting a consecutive chunk of symbols without respecting the sentence or any other semantic
boundary. Hence, the model lacks necessary contextual information needed to well predict the first
few symbols, leading to inefficient optimization and inferior performance. We refer to this problem
as context fragmentation.

To address the aforementioned limitations of fixed-length contexts, we propose a new architecture
called Transformer-XL (meaning extra long). We introduce the notion of recurrence into our deep
self-attention network. In particular, instead of computing the hidden states from scratch for each
new segment, we reuse the hidden states obtained in previous segments. The reused hidden states
serve as memory for the current segment, which builds up a recurrent connection between the segments. As a result, modeling very long-term dependency becomes possible because information can
be propagated through the recurrent connections. Meanwhile, passing information from the previous segment can also resolve the problem of context fragmentation. More importantly, we show
the necessity of using relative positional encodings rather than absolute ones, in order to enable
state reuse without causing temporal confusion. Hence, as an additional technical contribution, we
introduce a simple but more effective relative positional encoding formulation that generalizes to
attention lengths longer than the one observed during training.
Transformer-XL obtained strong results on five datasets, varying from word-level to character-level
language modeling. Transformer-XL improves the previous state-of-the-art (SoTA) results from
1.06 to 0.99 in bpc on enwiki8, from 1.13 to 1.08 in bpc on text8, from 20.5 to 18.3 in perplexity on
WikiText-103, and from 23.7 to 21.8 in perplexity on One Billion Word. On small data, TransformerXL also achieves a perplexity of 54.5 on Penn Treebank without finetuning, which is SoTA when
comparable settings are considered.
We use two methods to quantitatively study the effective lengths of Transformer-XL and the baselines. Similar to Khandelwal et al. (2018), we gradually increase the attention length at test time
until no further noticeable improvement (∼0.1% relative gains) can be observed. Our best model in
this settings use attention lengths of 1,600 and 3,800 on WikiText-103 and enwiki8 respectively. In
addition, we devise a metric called Relative Effective Context Length (RECL) that aims to perform
a fair comparison of the gains brought by increasing the context lengths for different models. In
this setting, Transformer-XL learns a RECL of 900 words on WikiText-103, while the numbers for
recurrent networks and Transformer are only 500 and 128.

# 2 RELATED WORK

In the last few years, the field of language modeling has witnessed many significant advances, including but not limited to devising novel architectures to better encode the context (Bengio et al.,
2003; Mikolov et al., 2010; Zilly et al., 2016; Krause et al., 2016; Grave et al., 2016b; Dauphin et al.,
2016; Chung et al., 2016; Merity et al., 2016; Kalchbrenner et al., 2016; Al-Rfou et al., 2018), improving regularization and optimization algorithms Zaremba et al. (2014); Inan et al. (2016); Press
& Wolf (2016); Merity et al. (2017); Gal & Ghahramani (2016), speeding up the Softmax computation (Morin & Bengio, 2005; Kuchaiev & Ginsburg, 2017; Grave et al., 2016a; Jozefowicz et al.,
2016), and enriching the output distribution family (Yang et al., 2017; Kanai et al., 2018).
To capture the long-range context in language modeling, a line of work directly feeds a representation of the wider context into the network as an additional input. Existing works range from ones
where context representations are manually defined (Mikolov & Zweig, 2012; Ji et al., 2015; Wang
& Cho, 2015) to others that rely on document-level topics learned from data (Dieng et al., 2016;
Wang et al., 2017).

More broadly, in generic sequence modeling, how to capture long-term dependency has been a longstanding research problem. From this perspective, since the ubiquitous adaption of LSTM, many efforts have been spent on relieving the vanishing gradient problem, including better initialization (Le
et al., 2015), additional loss signal (Trinh et al., 2018), augmented memory structure (Ke et al.,
2018) and others that modify the internal architecture of RNNs to ease the optimization Mikolov
et al. (2014); Koutnik et al. (2014); Wu et al. (2016); Li et al. (2018). Different from them, our
work is based on the Transformer architecture and shows that language modeling as a real-world
task benefits from the ability to learn longer-term dependency

# 3 MODEL


