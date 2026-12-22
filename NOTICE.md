# Public pronunciation reference - hosted corpus 2026-12-22

Source reference only, NOT active pronunciation correction and NOT a speech-quality
claim. All 634,608 records are LOCALLY UNREVIEWED; source phoneme alphabets are preserved.
The app bundles only a small baseline and downloads this corpus on demand. Each shard
is verified against the SHA-256 in manifest.json; manifest.json is signed (key id
`dict-2026-12`, SHA256withECDSA) and the app pins that public key.

## Counts

| Language | Records | Distinct words |
|---|---:|---:|
| English | 574,528 | 377,309 |
| Hindi | 33,904 | 30,642 |
| Punjabi | 3,230 | 3,230 |
| Urdu | 22,946 | 19,809 |

Total records: 634,608. Shards: 1024.

| Language | Source | Records |
|---|---|---:|
| English | cmudict | 135,164 |
| English | ipa-dict-en | 125,927 |
| English | librispeech | 206,507 |
| English | wikipron-eng | 106,930 |
| Hindi | google-hi-ur | 847 |
| Hindi | wikipron-hin | 33,057 |
| Punjabi | punjabi-cv | 3,230 |
| Urdu | google-hi-ur | 844 |
| Urdu | wikipron-urd | 7,708 |
| Urdu | zuhri-urdu | 14,394 |

## Modifications

Converted each upstream file to tab-separated rows, removed exact
duplicate rows and malformed or oversized rows. Nothing else was altered; no
phoneme-to-spelling conversion was performed. Rejection counts are in manifest.json.

## Sources and licences

1. **cmudict** (English). Carnegie Mellon University, CMU Pronouncing Dictionary
   https://raw.githubusercontent.com/cmusphinx/cmudict/74790861f652b15e4ac49015a90074ad62a27690/cmudict.dict
   Licence: CMU-permissive

2. **google-hi-ur** (Hindi, Urdu). Google LLC, language-resources hi_ur_pron.tsv
   https://raw.githubusercontent.com/google/language-resources/a90601024f07ab7e96c911243324e0adeb16da96/hi_ur/hi_ur_pron.tsv
   Licence: Apache-2.0

3. **punjabi-cv** (Punjabi). Ahn and Chodroff, VoxCommunis 2022; MFA Punjabi CV v2.0.0
   https://raw.githubusercontent.com/MontrealCorpusTools/mfa-models/d6eff86a42c6a90b641e17dfdf7a16555b934483/dictionary/punjabi/cv/v2.0.0/punjabi_cv.dict
   Licence: CC-BY-4.0-conservative

4. **zuhri-urdu** (Urdu). Humair Munir, URDU G2P (Zuhri) v1.0, 2025
   https://huggingface.co/datasets/humairmunirawn/UrduG2P/resolve/c51a56745251240f63be916a577b5edcf6204caf/advnc_output-28k.csv
   Licence: Apache-2.0

5. **wikipron-eng** (English). WikiPron (CUNY-CL), English US broad, Wiktionary data
   https://raw.githubusercontent.com/CUNY-CL/wikipron/d282e848a211ea31cfd730f0ced8bc8cdab9e83d/data/scrape/tsv/eng_latn_us_broad.tsv
   Licence: CC-BY-SA-3.0 (share-alike: the shards derived from this source are offered under the same licence)

6. **wikipron-hin** (Hindi). WikiPron (CUNY-CL), Hindi Deva broad, Wiktionary data
   https://raw.githubusercontent.com/CUNY-CL/wikipron/d282e848a211ea31cfd730f0ced8bc8cdab9e83d/data/scrape/tsv/hin_deva_broad.tsv
   Licence: CC-BY-SA-3.0 (share-alike: the shards derived from this source are offered under the same licence)

7. **wikipron-urd** (Urdu). WikiPron (CUNY-CL), Urdu Arab broad, Wiktionary data
   https://raw.githubusercontent.com/CUNY-CL/wikipron/d282e848a211ea31cfd730f0ced8bc8cdab9e83d/data/scrape/tsv/urd_arab_broad.tsv
   Licence: CC-BY-SA-3.0 (share-alike: the shards derived from this source are offered under the same licence)

8. **librispeech** (English). LibriSpeech lexicon (OpenSLR SLR11/SLR12)
   https://www.openslr.org/resources/11/librispeech-lexicon.txt
   Licence: CC-BY-4.0

9. **ipa-dict-en** (English). ipa-dict (open-dict-data), en_US, derived from CMUdict
   https://raw.githubusercontent.com/open-dict-data/ipa-dict/972cd67dd5f96bc5660e28070cde26e3928abcd7/data/en_US.txt
   Licence: MIT-data-from-CMUdict

Each source stays in its own tagged rows, so any single source can be removed later.

## Limits

No fluent review, voice-compatibility check or device test was performed.
Source validity flags are preserved as claims, not upgraded to our review.
