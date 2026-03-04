02-03-26
trained model 1 – Percentile Prediction Model

Model 1 is a regression-based machine learning model designed to predict JEE percentile from user-provided marks. It uses a Random Forest Regressor to capture the non-linear relationship between marks and percentile distribution.

03-03-26
Model 2 – Rank Prediction Engine
Model 2 converts the predicted percentile into an estimated All India Rank (AIR) using the official percentile definition of the Joint Entrance Examination Main.
Rank=100(100−Percentile)​×TotalCandidate

04-03-26
Model Rank and percentile predictor 
 The system follows a modular prediction pipeline:

User Input (Marks, Year)
→ Model 1 predicts Percentile
→ Model 2 converts Percentile to Rank
→ Final Output: Predicted Percentile + Estimated Rank

This architecture allows each component to be independently improved, making the system scalable for future extensions such as college prediction or admission recommendation systems.