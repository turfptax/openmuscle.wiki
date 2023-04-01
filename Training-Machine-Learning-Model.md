# Use the Demo folder for training your own model

## Train-Model.py

Train-Model.py is setup to use the 'Trained-Demo-Model.pkl' pickle file as an export.

The input CSV file is 'Data-Captures/training_file9_USED TO TRAIN MODEL.csv'

When you run the program it will feed in the data from the csv file and train it with the 12 features and the 4 labels. These labels are also referred to as tokens, but they are supplying the model with the desired outputs from the system.

For the demo file it takes ~2 minutes to train the model.

It will also export the 20% of the test data with the predictions to a CSV file.

The model is stored inside of the pickle file to be used to make live predictions.



