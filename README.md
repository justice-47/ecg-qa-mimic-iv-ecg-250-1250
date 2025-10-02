---
task_categories:
- audio-text-to-text
license: cc-by-4.0
dataset_info:
  features:
  - name: ecg_path
    dtype: string
  - name: text
    dtype: string
  - name: name
    dtype: string
  splits:
  - name: fold1_train
    num_bytes: 385929642
    num_examples: 1644451
  - name: fold1_test
    num_bytes: 165383430
    num_examples: 704765
  - name: fold2_train
    num_bytes: 385900140
    num_examples: 1644451
  - name: fold2_test
    num_bytes: 165412932
    num_examples: 704765
  - name: fold3_train
    num_bytes: 385931594
    num_examples: 1644451
  - name: fold3_test
    num_bytes: 165381478
    num_examples: 704765
  - name: fold4_train
    num_bytes: 385904360
    num_examples: 1644451
  - name: fold4_test
    num_bytes: 165408712
    num_examples: 704765
  - name: fold5_train
    num_bytes: 385960729
    num_examples: 1644451
  - name: fold5_test
    num_bytes: 165352343
    num_examples: 704765
  download_size: 736817694
  dataset_size: 2756565360
configs:
- config_name: default
  data_files:
  - split: fold1_train
    path: data/fold1_train-*
  - split: fold1_test
    path: data/fold1_test-*
  - split: fold2_train
    path: data/fold2_train-*
  - split: fold2_test
    path: data/data/fold2_test-*
  - split: fold3_train
    path: data/fold3_train-*
  - split: fold3_test
    path: data/fold3_test-*
  - split: fold4_train
    path: data/fold4_train-*
  - split: fold4_test
    path: data/fold4_test-*
  - split: fold5_train
    path: data/fold5_train-*
  - split: fold5_test
    path: data/fold5_test-*
---

# Dataset Card for ecg-qa-mimic-iv-ecg-250-1250

**Paper:** [Retrieval-Augmented Generation for Electrocardiogram-Language Models](https://huggingface.co/papers/2510.00261)
**Code:** [https://github.com/willxxy/ECG-Bench](https://github.com/willxxy/ECG-Bench)

## Dataset Details
This is a randomly split five fold dataset of the [MIMIC-IV-ECG](https://physionet.org/content/mimic-iv-ecg/1.0/) varaint of [ECG-QA](https://arxiv.org/abs/2306.15681) stratified based on patients (i.e., zero patient overlap between training and test).
The name of the dataset repository is `ecg-qa-mimic-iv-ecg-250-1250` where 250 refers to the sampling frequency and 1250 denotes 5 seconds.
The code to do the splitting is [here](https://github.com/willxxy/ECG-Bench/blob/main/ecg_bench/create_and_upload_hf.py).
The dataset contents are under the same license as the original [ECG-QA's license](https://github.com/Jwoo5/ecg-qa?tab=CC-BY-4.0-1-ov-file).

Any questions or issues, please do not hesitate to reach out to the maintainer of [ECG-Bench](https://github.com/willxxy).