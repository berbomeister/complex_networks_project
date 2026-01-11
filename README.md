# DATASET
the notebook ``dataset.ipynb`` includes the code needed to create the needed Data object for all other notebooks.
# EDA
The notebook ``EDA.ipynb`` includes initial data exploration.
# EMBEDDINGS
The notebooks ``GAT.ipynb``, ``GCN.ipynb``, ``SAGE.ipynb``, and ``node2vec.ipynb`` include the code needed to \
generate the embeddings from the corresponding method. They are used later on as features for the classification \
task.
# CLASSIFICATION
## ML methods
The notebook ``ML_methods.ipynb`` includes the tested machine learning methods used for classification. This \
includes training 305 independant logistic regression classifiers for each label, 305 indpendant logistic regression \
classifiers with implicit cross validation, 305 independant xgboost classifiers, and finally a MLP classifier \
based on the scikit-learn implementation of a MLP classifier. The notebook also includes the needed code to \
generate valid submissions for the competition.
> **_NOTE:_**  logistic regression with CV wasn't fully trained and tested because of time limitations. It was only used \
to compare with baseline logistic regression.
## Ensamble method
The notebook ``ensamble_method.ipynb`` includes the pipeline and additional data transformations needed to train \
a ensamble of a simple MLP and a message passing/diffusion enhanced MLP. The pipeline trains this ensamble for \
4 distinct seeds and outputs the result of averaging over all seeds as to resemble a bagging of multiple \
models.
> **_NOTE:_** Ensamble method was trained on a different train/val split, compared to the other ML methods. \
This was because the kmeans split yielded better results for the competition.
