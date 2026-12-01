# Indic Findings Register

**A dated, evidence-based register of findings from Sanskrit and Indic texts**: how these texts encode and protect knowledge (mantra codes, keys, locks and their activation), and knowledge that appears in them earlier than its mainstream "first discovery".

**By:** Cory Svensson, computer engineer and independent researcher. Contact: C.J.Svensson@proton.me. ORCID: https://orcid.org/0009-0007-1628-6065.

**Status: being assembled.** Entries are added only after every quotation, line reference and translation has been checked against the source by a reviewer without access to our notes; what changed after publication is listed in [CORRECTIONS.md](CORRECTIONS.md). Each release of the register will be archived with a DOI, so that every entry carries a public date.

## Why we work from the Sanskrit, not from translations

Translations are valuable: they let people understand what a text says at face value. But much of what these texts carry lives in the Sanskrit itself, and a translation cannot keep it. Some examples:

- **Code words.** A verse of the Tantrābhidhāna reads, in translation, "standing on blood, sky-mouthed, adorned by Dhūmrabhairavī, joined with nāda and bindu". In Sanskrit each phrase names a letter, and together they spell the seed syllable *hrīṃ*. The translation is accurate and, without the Sanskrit, the mantra is gone (entry R002, row 1).
- **Letter order.** The Lakṣmītantra (23.22) places "the other two" letters on the cheeks. Only the order of the Sanskrit alphabet tells you these are ḷ and ḹ, as the 1959 editor's gloss says (anyau ḷ ḹ varṇāvityarthaḥ).
- **Numbers written as words.** In the kaṭapayādi system the consonants of a word stand for digits, and in bhūtasaṃkhyā a word stands for a number by what it names ("fire" for 3, "Veda" for 4). Translated, the words remain and the number disappears.
- **Rules of the language.** Codes such as "the end of X" (the letter after X) depend on the alphabet's fixed order. Sandhi, the sound changes that join words, can carry a syllable across a word boundary. Metre fixes which syllables must be long or short in certain positions of the line.
- **Double meanings.** Many verses are built to be read two ways at once (śleṣa). A translator has to choose one.

This is also why careful digital transcriptions matter. One wrong letter changes a decoded syllable, and a reader can easily see the letter they expect rather than the one printed. Our editions are transcribed twice from the printed page, by the same AI model in separate sessions, with every difference settled from the scan and an outside human proofreading before version 1.0: see [Akṣara Editions](https://github.com/CorySvensson/sanskrit-akshara-editions).

## What an entry contains

| Field | What it holds |
|---|---|
| Claim | one plain sentence |
| Status | **tested** (a test with a control was run and passed), **text-stated** (the text says it explicitly), or **open question**. An entry with any open check is not published |
| Evidence | the texts, editions and verse or line references, with the original Sanskrit and a translation |
| Test | what was measured, the control it was compared with, and the result, including results that failed |
| Prior work | who noticed it before, with full references; credit comes first |
| Earlier than | (where it applies) for priority entries: the usual modern attribution, the dated Indian evidence, and what does and does not match |
| First recorded | the date the finding was first recorded in our working notes |

Claims that failed their tests stay in the register, marked as such. That is part of the evidence too.

## Entries

| id | claim | status |
|---|---|---|
| [R002](entries/R002-one-seed-many-spellings.md) | One seed, many spellings: hrīṃ in nine code-word sets (one decoded as hrīṃḥ), with who decoded each | text-stated |
| [R004](entries/R004-lineage-held-keys.md) | Lineage-held keys: the commentators' own statements | text-stated |
| [R007](entries/R007-hmryum-mahesa.md) | hmryūṃ as Maheśa's mantra (one verse in two Āgamas) | text-stated |

R002, R004 and R007 were withdrawn on 2026-11-30 and are republished in corrected form after a full re-check (see
[CORRECTIONS.md](CORRECTIONS.md)). R001 stays withdrawn: its content had errors (listed in CORRECTIONS.md) and its prior-work check is not complete. Review by specialists
is invited: corrections will be made openly and credited.

Entry numbers are kept: a withdrawn entry returns under its own number. Numbers not listed (R003, R005, R006) are entries not yet published.

## Related

- [Akṣara Editions](https://github.com/CorySvensson/sanskrit-akshara-editions): Sanskrit texts transcribed letter by letter from public-domain prints, free under CC BY 4.0 (review drafts).
- [Granthālaya](https://github.com/CorySvensson/indic-granthalaya): a library of Indic texts in the public domain, with every item's rights and edition checked *(being assembled)*.
- [Sanskrit Mantra Code Engine](https://github.com/CorySvensson/sanskrit-mantra-code-engine): a Python library of the letter codes of Sanskrit mantra literature, each table with its source, tested against the texts' own stated answers. DOI [10.5281/zenodo.24704292](https://doi.org/10.5281/zenodo.24704292).

## How to help

- **Discuss.** Questions, ideas and offers of help are welcome in [Discussions](https://github.com/CorySvensson/indic-findings-register/discussions).
- **Challenge an entry.** If a claim is wrong, overstated, or already published by someone else, open an issue with the reference. Corrections are credited.
- **Add prior work.** Point us to earlier scholarship on any entry.
- **Bring expertise.** Sanskritists, Indologists, historians of mathematics and of cryptography, and people from living traditions are all very welcome.

## Licence

Text of the register: Creative Commons Attribution 4.0 International (CC BY 4.0). Quotations from primary sources are credited to their editions.
