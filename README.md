# SMS Messages Spam Detection Using TensorFlow
## Info
This project trains an model using TensorFlow to classify SMS text as either spam or not spam. 
It uses a Bidirectional LSTM neural network and a publicly available spam SMS dataset.

## Requirements
Run this notebook in Google Colab, which already includes:
- TensorFlow
- Pandas
- Scikit-learn

Additional dependency:
pip install ipywidgets



## Files Included
- Lab3Part2Spam.ipynb (main notebook)
- spam_dataset.csv (dataset)
- spam_model.h5 (trained model)
- tokenizer.pkl (tokenizer)
- Lab3Pt2_Report.pdf (final report)

## How to Run
1. Open the notebook in Google Colab.
2. Upload the following files into the Colab session:
   - spam_model.h5
   - tokenizer.pkl
   - spam.csv (Optional - Won't Need)
3. Run all cells.
4. At the bottom of the notebook, in theinteractive UI, type any message and click classify to test the model.