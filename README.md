# Flight Price Prediction

A Flask web app that estimates a flight ticket price from the journey date, departure and arrival times, number of stops, airline and route, using a random forest model.

## Tech stack
Python, Flask, pandas, scikit-learn.

## Run it
The trained model (`flight_rf.pkl`) and the page assets are inside `Flight-Price-Prediction.zip`.

1. Unzip it and run the app from the `Flight-Price-Prediction-master1` folder.
2. Install the dependencies and start the server:

```bash
pip install flask flask-cors pandas scikit-learn
python app.py
```

The model was saved with an older scikit-learn, so you may need to install a matching version to load it.
