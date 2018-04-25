## LAB 2 DEEP LEARNING :

**NAME : SINDHUJA THOUTULA**

**CLASS ID : "48"**

**TASK :**  To perform text classification using CNN model with new dataset considering atleast five classes. 

**I)INTRODUCTION :** 

The task is to perform the text classification with CNN model considering any of the convenient datasets. CNNs (Convolutional Neural Networks) play the major role for in Image Classification. They comparatively use preprocessing when compared to many other image classification algorithms. Thus, CNN is used to successfully analyze visual images and texts. 

**II) OBJECTIVE :**

The primary motive of this assignment is to perform Text Classification by considering any five classes using CNN model with a data set and thereby obtaining the Tensor Board graph for the above. The task is also to calculate the values of Accuracy and Loss for the change in hyper parameters simultaneously.

Categories considered for text classification are : 

i)Technology

ii)Movies
 
iii)Social Media

iv)Politics
 
v)History 

**III) APPROACH :**

I have considered the CNN approach here for the text classification where five classes are considered in the selected data set. Later on, I have tried coding the text classificstion of CNN model using the “Tensorflow” library.
The graphs are also obtained in Tensorboard through the graph visualization commands of tensorflow for the above performed activity. Different parameters are considered to obtain different values of Accurary and Loss thereby to obtain the best. 

**IV) WORKFLOW:**

Workflow is as follows : 

•	Load the datasets.
•	Split them by words and clean.
•	Label them into five categories 
•	Declare all the parameters to use them.
•	Apply the embedding layer to make use of it in padding the sentences. 
•	Predictions are made and the class with the highest score has been selected. 
•	The Losses and Accuracies are calculated.
•	Graph is obtained and can be visualized using the Tensorboard.

**Code Screenshots :** 

![](https://github.com/SindhujaThoutula/Deep-Learning-Lab-2/blob/master/Document/SC1.PNG)

![](https://github.com/SindhujaThoutula/Deep-Learning-Lab-2/blob/master/Document/SC2.PNG)

![](https://github.com/SindhujaThoutula/Deep-Learning-Lab-2/blob/master/Document/SC3.PNG)

![](https://github.com/SindhujaThoutula/Deep-Learning-Lab-2/blob/master/Document/SC4.PNG)

**V) DATASET :**

Five different datasets are picked to perform the training and testing of the CNN model. 

**Technology :** 

This dataset deals with the technical stuff majorly about the Microsoft spyware tool majorly used as the educational tool.

![](https://github.com/SindhujaThoutula/Deep-Learning-Lab-2/blob/master/Document/tehc.PNG)

**Movies :**

This dataset dealt with the information related to movies, actors etc. 

![](https://github.com/SindhujaThoutula/Deep-Learning-Lab-2/blob/master/Document/Movies.PNG)

**Social Media :**

This dataset provided us with the information regarding the facilities and technologies related to usage of social networking. 

![](https://github.com/SindhujaThoutula/Deep-Learning-Lab-2/blob/master/Document/social.PNG)
  
**Politics :**

This dataset has mentioned everything about the current politics running and its issues. 

![](https://github.com/SindhujaThoutula/Deep-Learning-Lab-2/blob/master/Document/Politics.PNG)
 
**History :**

Gave us the information regaring the historical events that happened. 

![](https://github.com/SindhujaThoutula/Deep-Learning-Lab-2/blob/master/Document/his.txt)

**VI) PARAMETERS :** 

**Parameters considered are :** 

•	Learning Rate 
•	Training_iterations
•	Display_steps
•	EMBEDDING_SIZE
•	n_words
•	MAX_LABEL

Four sets of parameters are considered here to obtain better results. The considered parameters and the respective accuracies and loss calculated are given below through the screenshots. 

**1st Parameters set :** 

![](https://github.com/SindhujaThoutula/Deep-Learning-Lab-2/blob/master/Document/SP1.PNG)

**Loss obtained :**

![](https://github.com/SindhujaThoutula/Deep-Learning-Lab-2/blob/master/Document/SO1.PNG)

**Accuracy obtained :**

![](https://github.com/SindhujaThoutula/Deep-Learning-Lab-2/blob/master/Document/SO1.1.PNG)

**Accuracy obtained : 28%** 

**2nd Parameters set :** 

![](https://github.com/SindhujaThoutula/Deep-Learning-Lab-2/blob/master/Document/SP4.PNG)

**Loss obtained :** 

![](https://github.com/SindhujaThoutula/Deep-Learning-Lab-2/blob/master/Document/SO4.PNG)

**Accuracy obtained :**

![](https://github.com/SindhujaThoutula/Deep-Learning-Lab-2/blob/master/Document/SO4.1.PNG)

**Accuracy obtained = 31%** 

**3rd Parameters set :** 

![](https://github.com/SindhujaThoutula/Deep-Learning-Lab-2/blob/master/Document/SP2.PNG)

**Loss obtained :** 

![](https://github.com/SindhujaThoutula/Deep-Learning-Lab-2/blob/master/Document/SO2.PNG)

**Accuracy obtained :** 

![](https://github.com/SindhujaThoutula/Deep-Learning-Lab-2/blob/master/Document/SO2.1.PNG)

**Accuracy obtained = 40%**

**4th Parameters set :** 

![](https://github.com/SindhujaThoutula/Deep-Learning-Lab-2/blob/master/Document/SP3.PNG)

**Loss obtained :** 

![](https://github.com/SindhujaThoutula/Deep-Learning-Lab-2/blob/master/Document/SO3.PNG)

**Accuracy obtained :** 

![](https://github.com/SindhujaThoutula/Deep-Learning-Lab-2/blob/master/Document/SO3.1.PNG)

**Accuracy obtained = 48%** 

**VII) EVALUATION :**

The graphs of the CNN Model with the above considered datasets are obtained in Tensorboard and can be seen below : 

![](https://github.com/SindhujaThoutula/Deep-Learning-Lab-2/blob/master/Document/SG1.PNG)

**Accuracy graph :** 

![](https://github.com/SindhujaThoutula/Deep-Learning-Lab-2/blob/master/Document/SG2.PNG)

**Loss Graph :** 

![](https://github.com/SindhujaThoutula/Deep-Learning-Lab-2/blob/master/Document/SG3.PNG)

Thus from the obtained output it can be noted that the highest Accuracy found was 48% at which the Loss is found to be 0.6% which is nearly equal to zero. 
Also from the above graph, it can be noted that we didn’t achieve proper Accuracy and Loss for the testing data when comparted to that of the training. The Accuracy kept on increasing with adjustment of hyperparameters like the Learning Rate etc. 
As the motive was to obtain high Accuracy and low Loss, we have obtained the same and can also be further improved on changing the paramters in even more possible ways. 

**VIII) CONCLUSION :**

Thus it can be concluded that the text classification of CNN model is implement in a successful manner by considering the five different classes of a new data set as Politics, Movies, Social Media, Technology, History.

**IX) REFERENCES :**

http://www.wildml.com/2015/12/implementing-a-cnn-for-text-classification-in-tensorflow/

http://mlg.ucd.ie/datasets/bbc.html

www.youtube.com

www.tensorflow.com

**x) SOURCE CODE :** 

https://github.com/SindhujaThoutula/Deep-Learning-Lab-2/tree/master/Source





