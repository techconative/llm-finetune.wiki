To download model,

Ensure that you have [installed the requirements](https://github.com/techconative/llm-finetune/wiki/Install-requirements) and you're in your venv.

Run the below commands to download a model and have the checkpoints ready.

```shell
MODEL="codellama/CodeLlama-7b-Instruct-hf"

python scripts/download.py --repo_id $MODEL
python scripts/convert_hf_checkpoint.py --checkpoint_dir checkpoints/$MODEL
```