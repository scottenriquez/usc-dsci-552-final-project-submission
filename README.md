## Submission
All code and answers are located in `Enriquez_Scott_Final_Project.ipynb`. The notebook can be run in Google Colab as is. The `models/` folder only contains training history in CSV format and can be safely overwritten.

## Results
Runs were done on my MacBook using GPUs for all models except `VGG16`. I used CPU training and inference for `VGG16` due to hardware compatibiity issues. However, I have adjusted the code to use GPUs for everything by default and have tested the code for one epoch across all models on Google Colab.