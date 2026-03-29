# space-debris-Trajectory-prediction
Bidirectional LSTM network to predict the 3D error vector (e_x, e_y, e_z) that SGP4 produces. This AI model learns the complex error patterns from factors like atmospheric drag. The final, corrected prediction is Prediction_{Hybrid} = Prediction_{SGP4} + Prediction_{AI_Error}.
