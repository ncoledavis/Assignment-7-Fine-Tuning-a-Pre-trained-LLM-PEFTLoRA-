# Nathaniel Davis
# distilbert-base-uncased
# Data Set IMDB
# https://youtu.be/Fng66vMICI0

# LoRA Fine-Tuning Summary

## 1. LoRA Configuration Parameters
- **task_type**: `TaskType.SEQ_CLS`  
  Specifies the downstream task as sequence classification.

- **r**: `8`  
  Rank of the low-rank decomposition; controls the size of the adapter matrices.

- **lora_alpha**: `16`  
  Scaling factor applied to the LoRA updates.

- **lora_dropout**: `0.10`  
  Dropout applied to LoRA layers during training to prevent overfitting.

- **target_modules**: `["q_lin", "v_lin"]`  
  Indicates which modules in the transformer architecture will be adapted (query and value projection layers in attention).

---

## 2. Final Evaluation Metrics on Test Set
- **Accuracy**: `0.8996` (≈ **89.96%**)  
- **F1-Score**: `0.8996` (≈ **89.96%**)  

These metrics reflect strong performance after fine-tuning with LoRA on the IMDb sentiment classification task.

---

## 3. Why LoRA Saves Computational Resources
LoRA (Low-Rank Adaptation) reduces computational cost because:

- Instead of updating all model parameters (which can be hundreds of millions), LoRA **freezes the original weights** and introduces small trainable matrices of rank `r` inside attention layers.
- This drastically **reduces the number of trainable parameters** (in this case, only ~1.09% of the total parameters were trainable).
- Smaller trainable components mean:
  - **Lower memory footprint** (less GPU RAM required).
  - **Faster training** (fewer gradients to compute and update).
  - **Easier deployment** (you can store and share only the adapter weights, not the entire model).

In short, LoRA achieves efficient fine-tuning by leveraging low-rank decomposition, making large language model adaptation feasible on consumer-grade GPUs.
``
