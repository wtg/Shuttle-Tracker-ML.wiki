The model is an LSTM with 128 cells to a Dense layer with 2 outputs. The model tracks 4 metrics: training loss, training accuracy, validation loss, and validation accuracy. Loss is mean squared error and accuracy is mean absolute percentage error. The optimizer used is Adam because it's a good general-purpose optimizer. <br>
![image](https://user-images.githubusercontent.com/68039602/161845601-9d676684-0373-430e-ae44-3ce80c76fd9c.png)
Input shape to the model is a tensor of shape (batch_size, 5, 2), where 5 corresponds to the number of timesteps and 2 corresponds to the latitude and longitude at the timestep. Output shape from the first layer is a tensor of shape (batch_size, 128), where 128 corresponds to the number of LSTM cells in the model. The final output shape from the model is a tensor of shape (batch_size, 2), where 2 is the latitude and longitude guess for the timestep after the input samples. For all layers, num_samples can be modified using the TensorFlow batch_size and will not affect model performance. The training label tensor is of shape (num_smaples, 2), where 2 is the ground truth latitude and longitude value for the timestep after the input sequence and is split into tensors of shape (batch_size, 2) to evaluate training and validation accuracy.  <br>
An example run of the model over 30 epochs is shown below (takes about 26ms per step, 43 steps per epoch): <br>
Train loss: <br>
![image](https://user-images.githubusercontent.com/68039602/161846974-076c7c81-744c-4379-9e60-aee27243de43.png) <br>
Validation loss: <br>
![image](https://user-images.githubusercontent.com/68039602/161847078-917db481-f67d-4cb0-a64b-8b1c2797d384.png) <br>
Training error: <br>
![image](https://user-images.githubusercontent.com/68039602/161847162-e5fad912-81c6-4b51-8801-6062d15351b4.png) <br>
Validation error: <br>
![image](https://user-images.githubusercontent.com/68039602/161847202-1f1de20e-1c23-48b8-9d63-9a268dddc2a4.png) <br>
Evaluating the model on larger dataset: <br>
![image](https://user-images.githubusercontent.com/68039602/161847603-3eec26c3-bb68-4518-a8f8-de6dff3794e0.png) <br>
Preprocessing runs through dataset and finds sequences with time difference of 5 seconds (uniform timestep is needed for RNN to learn). Any sequence less than length 5 is ignored, and any sequences greated than length 5 is split into overlapping sequences of length 5. 