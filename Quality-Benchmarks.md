- [Methodology](#methodology)
- [Caveats](#caveats)
- [Models](#models)
  - [Latest](#latest)
    - [EN V1](#en-v1)
    - [DE V1](#de-v1)
    - [ES V1](#es-v1)

For your convenience, we provide a set of benchmarks on publicly available datasets. We chose Google's STT as a decent approximation of a high quality enterprise solution available commercially and in many languages.

# Methodology

Translate this [article](https://www.silero.ai/stt-quality-metrics/).

# Caveats

Unlike many solutions available off-the-shelf our models (expecially the Enterprise Edition models) feature generalization across the following domains:

- Video;
- Lectures;
- Narration;
- Phone calls;
- Various noises, codecs, recording methods and conditions;

Any "in-the-wild" speech with sufficient SNR and recording quality should work reasonably fine by design. The main caveat is that our models **work poorly with far-field audio and extremely noisy audio**.

Though our models work fine with 8kHz audio (phone calls), for simplicity we always resample to 16 kHz. Robustness is built into the models themselves.

# Models

## Latest

- All of these tests were run in early September 2020;
- Google was used as a main reference in terms of quality;
- CE = Community Edition;
- EE = Enterprise Edition;

All of the below metrics are WER (word error rate).

### EN V1

| Dataset                              | Silero CE | Silero EE | Google Video Premium | Google Phone Premium |
|--------------------------------------|-----------|-----------|----------------------|----------------------|
| **AudioBooks**                       |           |           |                      |                      |
| en_v001_librispeech_test_clean       | 8.6       | 6.8       | 7.8                  | 8.7                  |
| en_librispeech_val                   | 14.4      | 11.4      | 11.3                 | 13.1                 |
| en_librispeech_test_other            | 20.6      | 17        | 16.2                 | 19.1                 |
|                                      |           |           |                      |                      |
| **Lecture / speech**                 |           |           |                      |                      |
| en_multi_ted_test_he                 | 16.6      | 12.5      | 15.3                 | 14.1                 |
| en_multi_ted_test_common             | 21.2      | 17.5      | 16.9                 | 16                   |
| en_multi_ted_val                     | 23.5      | 20.1      | 22.7                 | 20.8                 |
|                                      |           |           |                      |                      |
| **In the wild**                      |           |           |                      |                      |
| en_common_voice_val                  | 27.5      | 21.6      | 20.8                 | 20.8                 |
| en_common_voice_test                 | 32.6      | 26        | 22.2                 | 24                   |
|                                      |           |           |                      |                      |
| **VOIP / calls**                     |           |           |                      |                      |
| en_voip_test                         | 9         | 8.2       | 19.7                 | 18.3                 |
|                                      |           |           |                      |                      |
| **British Dialects**                   |           |           |                      |                      |
| en_uk_dialects_midlands_english_female | 16.7      | 11.6      | 9.6                  | 8.4                  |
| en_uk_dialects_southern_english_female | 16.7      | 11.8      | 10.8                 | 9.3                  |
| en_uk_dialects_welsh_english_female    | 17.1      | 12.5      | 20.5                 | 10.5                 |
| en_uk_dialects_southern_english_male   | 17.9      | 13.1      | 11.5                 | 10.6                 |
| en_uk_dialects_welsh_english_male      | 18.6      | 13.8      |                      | 12.1                 |
| en_uk_dialects_northern_english_male   | 20        | 14.4      | 15.5                 | 11.7                 |
| en_uk_dialects_scottish_english_male   | 21.3      | 15.7      | 10                   | 11.3                 |
| en_uk_dialects_midlands_english_male   | 21.7      | 15.7      | 11.8                 | 10.3                 |
| en_uk_dialects_northern_english_female | 22        | 15.6      | 15                   | 12.7                 |
| en_uk_dialects_scottish_english_female | 22.2      | 16.2      | 13.5                 | 12.6                 |
| en_uk_dialects_irish_english_male      | 32.7      | 26.2      | 25.5                 | 21.9                 |
|                                                 |           |           |                      |                      |
| **Far-field / very noisy**                      |           |           |                      |                      |
| en_voices_rm2_clo_none_stu_manifest             | 17.3      | 13.5      | 21.5                 | 27                   |
| en_voices_rm2_far_none_lav_manifest             | 31.4      | 26.3      | 27.5                 | 42.3                 |
| en_voices_rm4_far_none_stu_manifest             | 33.5      | 28.5      | 43.2                 | 43.2                 |
| en_voices_rm3_clo_none_stu_manifest             | 34.5      | 29.7      | 28.6                 | 40.8                 |
| en_voices_rm2_far_musi_stu_manifest             | 35.4      | 30.6      | 30.6                 | 42.4                 |
| en_voices_rm2_far_babb_stu_manifest             | 39.3      | 34.6      | 38.5                 | 48.2                 |
| en_voices_rm3_clo_musi_stu_manifest             | 46.9      | 42.8      | 38.1                 | 51.8                 |
| en_voices_rm4_ceo_none_lav_manifest             | 50.3      | 46.1      | 42.9                 | 52.5                 |
| en_voices_rm3_far_none_stu_manifest             | 78.9      | 78.3      | 68.8                 | 81.6                 |

### DE V1

At the moment of this test, there was no premium model available for Google.
There were several models for several regions, but with minor differences we chose the default German model.

| Dataset                       | CE   | EE   | Google |
|-------------------------------|------|------|--------|
| **AudioBooks**                |      |      |        |
| de_caito_manifest_val         | 12.5 | 8.7  | 19.5   |
|                               |      |      |        |
| **Narration**                 |      |      |        |
| de_voxforge_manifest_val      | 3.8  | 2.3  | 5.9    |
|                               |      |      |        |
| **In the wild**               |      |      |        |
| de_common_voice_test_manifest | 28.0 | 17.6 | 16.1   |
| de_common_voice_val_manifest  | 24.9 | 15.0 | 14.0   |
| de_telekinect_dev_manifest    | 28.1 | 18.6 | 13.5   |
| de_telekinect_test_manifest   | 28.3 | 19.4 | 15.7   |

### ES V1

TBD
