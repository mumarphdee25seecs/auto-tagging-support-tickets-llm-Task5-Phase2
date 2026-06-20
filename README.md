# Auto Tagging Support Tickets Using LLM

## Objective
The objective of this task is to automatically tag support tickets into categories using a language model.

## Dataset
A Kaggle support ticket dataset was used. Since the dataset did not contain a direct ticket message column, important structured fields were combined to create a ticket_text field.

## Target Label
The priority column was used as the classification tag.

## Methodology
1. Loaded the Kaggle support ticket dataset.
2. Created ticket_text by combining important ticket-related columns.
3. Used priority as the target tag.
4. Encoded priority labels into numeric labels.
5. Split the dataset into training and testing sets.
6. Tokenized ticket_text using DistilBERT tokenizer.
7. Fine-tuned DistilBERT for support ticket classification.
8. Evaluated the model using accuracy and weighted F1-score.
9. Generated top 3 probable tags for a given ticket.

## Technologies Used
- Python
- Google Colab
- Hugging Face Transformers
- DistilBERT
- Scikit-learn
- Pandas
- PyTorch

## Evaluation Metrics
- Accuracy
- Weighted F1-score

## Final Summary
This project demonstrates automated support ticket tagging using a transformer-based language model.
