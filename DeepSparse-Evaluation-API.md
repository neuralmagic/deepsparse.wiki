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
                   integration="llm-evaluation-harness",
                   limit=2)
print(results.formatted)
```

```bash
[Evaluation(task='llm_evaluation_harness', dataset=Dataset(type=None, name='gsm8k', config={'model': None, 'model_args': '', 'num_fewshot': 0, 'batch_size': 1, 'batch_sizes': [], 'device': None, 'no_cache': False, 'limit': 2.0, 'bootstrap_iters': 100000, 'description_dict': {}}, split=None), metrics=[Metric(name='acc', value=0.5), Metric(name='acc_stderr', value=0.5)], samples=None), Evaluation(task='llm_evaluation_harness', dataset=Dataset(type=None, name='hellaswag', config={'model': None, 'model_args': '', 'num_fewshot': 0, 'batch_size': 1, 'batch_sizes': [], 'device': None, 'no_cache': False, 'limit': 2.0, 'bootstrap_iters': 100000, 'description_dict': {}}, split=None), metrics=[Metric(name='acc', value=0.0), Metric(name='acc_stderr', value=0.0), Metric(name='acc_norm', value=0.5), Metric(name='acc_norm_stderr', value=0.5)], samples=None)]
```


### CLI

The user can also use the Command Line Interface to run DeepSparse Evaluation module:

```bash
deepsparse.eval --target hf:neuralmagic/mpt-7b-gsm8k-pruned60-quant-ds --datasets gsm8k -i llm_evaluation_harness --limit 2
```

```bash
2023-11-20 10:54:26 __main__     INFO     Target to evaluate: hf:neuralmagic/mpt-7b-gsm8k-pruned60-quant-ds
2023-11-20 10:54:26 __main__     INFO     A pipeline with the engine type: deepsparse will be created
2023-11-20 10:54:26 __main__     INFO     Datasets to evaluate on: ['gsm8k', 'hellaswag']
Batch size: 1
Splits to evaluate on: None
Metrics to evaluate on: None
Additional integration arguments supplied: {'limit': '2'}
...
Task: gsm8k; number of docs: 1319
Task: gsm8k; document 0; context prompt (starting on next line):
...
Task: hellaswag; number of docs: 10042
Task: hellaswag; document 0; context prompt (starting on next line):
...
Running greedy_until requests
0it [00:00, ?it/s]
Running loglikelihood requests
0it [00:00, ?it/s]
2023-11-20 10:55:11 __main__     INFO     Evaluation done. Results:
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
                "limit": 2.0,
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
                "limit": 2.0,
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
2023-11-20 10:55:11 __main__     INFO     Saving the evaluation results to /home/ubuntu/damian/deepsparse/result.json
```


​


### Future features:
- include the second evaluation integration: `perplexity evaluation` (for text generation pipelines)
- enable the module to initialize sparsified models (e.g. torch) from targets to evaluate. The initialization function would be imported from SparseML
- support for defining custom evaluation metrics
