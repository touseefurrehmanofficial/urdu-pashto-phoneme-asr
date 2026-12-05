# Phoneme-based crosslingual ASR for Urdu and Pashto - first experiments

Early work on adapting the Whistle phoneme-based multilingual model to Urdu (and later Pashto), following the CAT
toolkit recipes. All results here are **preliminary**: single runs, greedy CTC decoding, and phoneme error rates measured
against LanguageNet G2P references, which my lexicon audit shows are often wrong.

## What is here

| Path | Content |
|---|---|
| `notebooks/01_data_and_lexicon.ipynb` | Common Voice 27.0 Urdu and FLEURS statistics, training subsets and splits, LanguageNet G2P lexicons (urdu_2_4_4, pushto_8_3_2), phone coverage against Whistle-S, word lists for the lexicon audit. CPU only. |
| `notebooks/02_whistle_finetune_urdu.ipynb` | Whistle-S zero-shot and phoneme fine-tuning on 10 min and 1 h of Urdu (CAT recipe `egs/cv-lang10/exp/Crosslingual/pl/Multi._phoneme_ft_phoneme_1h`), PER on Common Voice and FLEURS, per-phone errors. One T4 GPU. |
| `lexicon/urdu_top300_checked.tsv` | The 300 most frequent Urdu words: checked pronunciation vs LanguageNet output (column `checked`: `marked` = checked row by row, `read-through` = confirmed in a read-through). Notation is normalised (e.g. ɟʝ written as d͡ʒ). |
| `lexicon/pashto_top200_preliminary.tsv` | Same for Pashto; preliminary, still needs review by a fluent Pashto reader. |
| `results/g2p_audit_results.json` | G2P error rates, error types and most common confusions. |
| `results/whistle_finetune_urdu_results.json` | Fine-tuning results: PER, substitutions/deletions/insertions, per-phone error rates, top confusions, training curves. |

## Results so far

Data: Common Voice Scripted Speech 27.0 Urdu has 67,940 validated clips (77.58 h by summed clip durations; the dataset
page reports 79.85 h) from 420 speakers, but the official train split holds only 8.38 h from 79 speakers.

LanguageNet G2P against checked pronunciations:

| Language | Words | Words with a mismatch | PER (strict) | PER (lenient) |
|---|---|---|---|---|
| Urdu | 300 | 95.0% | 45.5% | 40.5% |
| Pashto (preliminary) | 197 | 65.0% | 23.6% | 18.0% |

Whistle-S (90 M parameters) fine-tuned on Urdu, PER against LanguageNet references:

| Training data | CV 27.0 official test | FLEURS ur_pk test |
|---|---|---|
| none (zero-shot) | 85.8% | 84.8% |
| 10 minutes | 43.4% | 47.7% |
| 1 hour | 32.9% | 38.2% |
| 1 hour, new phones initialised from their base phone | 34.3% | 39.3% |

After 1 hour, retroflex sounds are the hardest class (64.9% error), followed by aspirated/breathy (54.6%) and long vowels
(42.0%); dental sounds are at 17.3%. The most frequent confusions are between symbols the G2P uses inconsistently
(/eː/-/ɛː/, /ʔ/-/ɑː/ for alef, /h/-/ɦ/), so part of the measured PER may come from the references rather than the acoustics.

## Running it

Both notebooks run on Kaggle (internet on). Notebook 1 needs a Mozilla Data Collective API key stored as the Kaggle Secret
`MDC_API_KEY` and the Common Voice 27.0 Urdu terms accepted on the dataset page. Notebook 2 needs a GPU and the output of
notebook 1 attached as input. The Whistle-S checkpoint is downloaded from Hugging Face (THU-SPMI/whistle-small) and only
`cat/shared/encoder.py` and `layer.py` from the CAT repository are used.

## Data

No Common Voice or FLEURS audio, transcripts or sentences are included: the Common Voice datasheet does not allow re-sharing
the dataset. Get Common Voice 27.0 Urdu from the Mozilla Data Collective and FLEURS from Hugging Face (google/fleurs).

## Next steps

1. Evaluate the same 1-hour model on the same test utterances with LanguageNet and with checked pronunciations, restricted to words in the checked list.
2. Beam-16 decoding and repeated seeds; the full 8.38 h official train split; the speaker-disjoint custom test set.
3. A Pashto baseline after the Pashto lexicon audit is reviewed.
4. P2G for WER, then JSA-SPG with a small set of checked phoneme labels.

## References

- S. Yusuyin, T. Ma, H. Huang, W. Zhao, Z. Ou, "Whistle: Data-efficient multilingual and crosslingual speech recognition via weakly phonetic supervision," IEEE/ACM TASLP, 2025.
- S. Yusuyin, T. Ma, H. Huang, Z. Ou, "Pronunciation-lexicon free training for phoneme-based crosslingual ASR via joint stochastic approximation," IEEE/ACM TASLP, 2026.
- CAT toolkit: https://github.com/thu-spmi/CAT
- LanguageNet G2P models: https://github.com/uiuc-sst/g2ps
- Mozilla Common Voice Scripted Speech 27.0 - Urdu, Mozilla Data Collective, 2026 (CC0-1.0).
- A. Conneau et al., "FLEURS: Few-shot learning evaluation of universal representations of speech," IEEE SLT, 2022.

Code in this repository: MIT License.
