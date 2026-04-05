# Coursework 2: Advanced LLM Applications

**Module:** COMM117 - Large Language Models and Applications  
**Weight:** 70% of total module mark  
**Module Leader:** Ronghui Mu

## Project Summary

This coursework applies large language models to realistic tasks, including fine-tuning pipelines, retrieval-augmented generation systems, and model behavior analysis using DistilBERT on sequence classification tasks.

## Submitted Files

- `COMM117_720017170.ipynb` - Main implementation notebook
- `COMM117_720017170.mp4` - Video presentation
- `COMM117_720017170.pdf` - Presentation slides

## Key Results

### Fine-Tuning Comparison: Full vs LoRA

| Metric | Full Fine-Tuning | LoRA (Parameter-Efficient) |
|--------|-----------------|--------------------------|
| **Accuracy** | 89.8% | 85.7% |
| **F1 Score** | 0.895 | 0.855 |
| **Training Time** | 304.39s | 156.05s (49% faster) |
| **Trainable Parameters** | 66.95M | 739K (99% reduction) |

**Key Insight:** Full fine-tuning achieved higher performance by adapting all model parameters. LoRA provided a compelling trade-off, reducing training time by nearly half while maintaining competitive performance with significantly fewer learnable parameters.

## Components Implemented

1. **Fine-Tuning Pipelines** - Compared full fine-tuning vs. LoRA (PEFT) on DistilBERT
2. **Evaluation Metrics** - Computed accuracy and F1 scores with early stopping
3. **RAG System** - Retrieval-augmented generation for question answering
4. **Model Analysis** - Analyzed trade-offs between parameter efficiency and performance

## Technologies Used

- PyTorch & Hugging Face Transformers
- PEFT (Parameter-Efficient Fine-Tuning) with LoRA
- Sentence Transformers for embeddings
- Evaluation metrics: Accuracy, F1, Loss tracking
- Jupyter Notebook for implementation
