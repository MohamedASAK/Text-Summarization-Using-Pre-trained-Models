# Text Summarization Using Pre-trained Models

This project demonstrates text summarization using pre-trained models (BART) and extractive methods (TextRank) on the CNN/DailyMail dataset.

## Features

- **Abstractive Summarization**: Uses Hugging Face's BART model to generate summaries.
- **Extractive Summarization**: Uses the TextRank algorithm via the `sumy` library.
- **Evaluation**: ROUGE metrics for summary quality.
- **Fine-Tuning**: Example code for fine-tuning BART on a subset of the dataset.

## Requirements

- Python 3.7+
- Jupyter Notebook
- Libraries: `transformers`, `datasets`, `rouge-score`, `sumy`, `nltk`, `torch`, `numpy`, `pandas`

## Usage

1. Install dependencies:
    ```sh
    pip install transformers datasets rouge-score sumy nltk torch numpy pandas
    ```

2. Open the notebook:
    ```
    Text Summarization Using Pre-Trained Models.ipynb
    ```

3. Run the cells to:
    - Import libraries
    - Load the CNN/DailyMail dataset
    - Generate summaries using BART
    - Evaluate with ROUGE
    - Perform extractive summarization with TextRank
    - Fine-tune BART and evaluate

## Dataset

- [CNN/DailyMail](https://huggingface.co/datasets/cnn_dailymail) via Hugging Face `datasets`.

## References

- [Hugging Face Transformers](https://github.com/huggingface/transformers)
- [Sumy](https://github.com/miso-belica/sumy)
- [ROUGE Score](https://github.com/google-research/google-research/tree/master/rouge)