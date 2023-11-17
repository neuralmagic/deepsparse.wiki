# DeepSparse Evaluation API Documentation

The DeepSparse Evaluation API aims to provide a comprehensive and flexible toolset for evaluating various machine learning models and pipelines. This includes support for various datasets, metrics, and integrations with popular machine-learning libraries.
​
## Features
1. Evaluation of various machine-learning models, served either in their native framework or within Deepsparse pipelines.
2. Support for Multiple Datasets
3. Users should be able to define and utilize a variety of evaluation metrics.
4. The API should integrate seamlessly with popular machine-learning libraries.
5. Evaluation results are saved to both JSON and YAML formats.
6. The API provides progress updates during the evaluation process.
7. Support for batch processing of evaluation samples.
8. The users can specify the backend engine for evaluation.
​
## Usage

### API
```python
from deepsparse.evaluation import evaluate

results = evaluate(target="hf:neuralmagic/mpt-7b-gsm8k-pruned60-quant-ds",
                   datasets=["gsm8k", "hellaswag"],
                   integration="llm-evaluation-harness")
```


### CLI

The user can also use the Command Line Interface to run DeepSparse Evaluation module:

```bash
deepsparse.eval --target hf:neuralmagic/mpt-7b-gsm8k-pruned60-quant-ds --datasets gsm8k -i llm_evaluation_harness --limit 2
```

```bash
2023-11-17 11:22:47 __main__     INFO     Target to evaluate: hf:neuralmagic/mpt-7b-gsm8k-pruned60-quant-ds
2023-11-17 11:22:47 __main__     INFO     A pipeline with the engine type: deepsparse will be created
2023-11-17 11:22:47 __main__     INFO     Datasets to evaluate on: ['gsm8k', 'hellaswag']
Batch size: 1
Splits to evaluate on: None
Metrics to evaluate on: None
Fetching 9 files: 100%|█████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████| 9/9 [00:00<00:00, 65879.12it/s]
2023-11-17 11:22:47 deepsparse.transformers.pipelines.text_generation INFO     Compiling an auxiliary engine to process a prompt with a larger processing length. This improves performance, but may result in additional memory consumption.
DeepSparse, Copyright 2021-present / Neuralmagic, Inc. version: 1.6.0.20231115 COMMUNITY | (8ac4188c) (release) (optimized) (system=avx2, binary=avx2)
[7f9a22d7e700 >WARN<  operator() ./src/include/wand/utility/warnings.hpp:14] Generating emulated code for quantized (INT8) operations since no VNNI instructions were detected. Set NM_FAST_VNNI_EMULATION=1 to increase performance at the expense of accuracy.
Task: gsm8k; number of docs: 1319
Task: gsm8k; document 0; context prompt (starting on next line):
Question: Jared is trying to increase his typing speed. He starts with 47 words per minute (WPM). After some lessons the next time he tests his typing speed it has increased to 52 WPM. If he continues to increase his typing speed once more by 5 words, what will be the average of the three measurements?
Answer:
(end of prompt on previous line)
Requests: Req_greedy_until('Question: Jared is trying to increase his typing speed. He starts with 47 words per minute (WPM). After some lessons the next time he tests his typing speed it has increased to 52 WPM. If he continues to increase his typing speed once more by 5 words, what will be the average of the three measurements?\nAnswer:', {'until': [':', 'Question:', 'Question']})[None]

Task: hellaswag; number of docs: 10042
Task: hellaswag; document 0; context prompt (starting on next line):
Personal Care and Style: How to increase breast size with a bra. Check your bra size. Wearing a bra that is too big will not make your breasts look larger. That is why it is important to wear the right size bra for you.
(end of prompt on previous line)
Requests: [Req_loglikelihood('Personal Care and Style: How to increase breast size with a bra. Check your bra size. Wearing a bra that is too big will not make your breasts look larger. That is why it is important to wear the right size bra for you.', ' You can visit a lingerie shop and have them measure you to help you fit a bra to your size, or measure yourself before you shop for a new bra to ensure that you get a good fit. Use a flexible tape measure, like one found in a sewing kit.')[0]
, Req_loglikelihood('Personal Care and Style: How to increase breast size with a bra. Check your bra size. Wearing a bra that is too big will not make your breasts look larger. That is why it is important to wear the right size bra for you.', ' This is why it is important to keep your breasts under protection when in the shower and only wear bras that are larger than your breast size. If you are not wearing a bra, try wearing something that is a little bigger.')[0]
, Req_loglikelihood('Personal Care and Style: How to increase breast size with a bra. Check your bra size. Wearing a bra that is too big will not make your breasts look larger. That is why it is important to wear the right size bra for you.', ' For a girl, a bra with a support strap will be easier for her, because most women are unable to pull through bra straps and bras that are too small will not be able to support breasts from side-to-side. Many bras have even been created that cover the breast side, and can be sent to other women in the world to make them look bigger.')[0]
, Req_loglikelihood('Personal Care and Style: How to increase breast size with a bra. Check your bra size. Wearing a bra that is too big will not make your breasts look larger. That is why it is important to wear the right size bra for you.', ' Choose a color that is flattering to your breast type and specific event, in addition to those that make you uncomfortable. Look for sports bras made from natural material, such as spandex or lycra, as this is a more breathable bra.')[0]
]
Running greedy_until requests
0it [00:00, ?it/s]
Running loglikelihood requests
100%|██████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████| 8/8 [00:16<00:00,  2.11s/it]
2023-11-17 11:23:50 __main__     INFO     Evaluation done. Results:
[
    {
        "task": "llm_evaluation_harness",
        "dataset": {
            "type": null,
            "name": "gsm8k",
            "config": {
                "model": null,
                "model_args": "",
                "num_fewshot": 0,
                "batch_size": 1,
                "batch_sizes": [],
                "device": null,
                "no_cache": false,
                "limit": 2,
                "bootstrap_iters": 100000,
                "description_dict": {}
            },
            "split": null
        },
        "metrics": [
            {
                "name": "acc",
                "value": 0.5
            },
            {
                "name": "acc_stderr",
                "value": 0.5
            }
        ],
        "samples": null
    },
    {
        "task": "llm_evaluation_harness",
        "dataset": {
            "type": null,
            "name": "hellaswag",
            "config": {
                "model": null,
                "model_args": "",
                "num_fewshot": 0,
                "batch_size": 1,
                "batch_sizes": [],
                "device": null,
                "no_cache": false,
                "limit": 2,
                "bootstrap_iters": 100000,
                "description_dict": {}
            },
            "split": null
        },
        "metrics": [
            {
                "name": "acc",
                "value": 0.0
            },
            {
                "name": "acc_stderr",
                "value": 0.0
            },
            {
                "name": "acc_norm",
                "value": 0.5
            },
            {
                "name": "acc_norm_stderr",
                "value": 0.5
            }
        ],
        "samples": null
    }
]
2023-11-17 11:23:50 __main__     INFO     Saving the evaluation results to /home/ubuntu/damian/deepsparse/result.json
```


​


### Future features:
- include the second evaluation integration: `perplexity evaluation` (for text generation pipelines)
- enable the module to initialize sparsified models (e.g. torch) from targets to evaluate. The initialization function would be imported from SparseML
- support for defining custom evaluation metrics
