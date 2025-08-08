---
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
    path: data/fold2_test-*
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
