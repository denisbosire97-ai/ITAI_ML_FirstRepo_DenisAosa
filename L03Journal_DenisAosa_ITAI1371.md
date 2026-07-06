# Reflective Journal: ML Workflow & Learning Types
**Student Name**: Denis Aosa  
**Student ID**: 217409436  
**Course**: ITAI 1371 - Introduction to Machine Learning  
**Assignment**: Module 3 Lab  

---

## 1. Deep Analysis of My Learning Process & Concept Breakthroughs

Working through the Module 3 Lab has significantly deepened my conceptual understanding of the end-to-end Machine Learning (ML) lifecycle. Previously, machine learning felt like an abstract collection of algorithms and code snippets. However, manually tracing the data path through all 25 cells of the lab notebook provided a cohesive, structural view of the workflow.

My biggest breakthrough occurred during the **Data Splitting** phase. I initially struggled with the distinction between training accuracy and testing accuracy. However, working through the code demonstrated how a model (specifically the Decision Tree) can achieve high performance on the training set but drop in accuracy on the test set. This visual drop in performance made the concept of **overfitting** click: a model can easily memorize the noise in the training set rather than learning generalizable patterns. I now understand why having a completely separate test set—an "unseen answer key"—is the gold standard for honest model validation.

## 2. Navigating the 6-Step Machine Learning Lifecycle

The 6-step lifecycle is a structured roadmap that ensures statistical integrity. Tracing these stages in the wine classification project taught me several practical insights:

1. **Data Preparation**: Clean data is the foundation of any ML project. I realized that data shapes and structures must be thoroughly inspected (using shape, columns, and value distributions) before any mathematical models are applied.
2. **Feature Selection**: For our baseline models, we selected four chemical properties (alcohol, malic acid, ash, and alcalinity of ash). This taught me that choosing the right features is often more important than choosing a complex model. Feature engineering determines the ceiling of model performance.
3. **Data Splitting**: We used `train_test_split` with a 20% test size and a `stratify=y` parameter. Learning about stratification was a key highlight: it ensures that each class is represented in the exact same proportion in both training and test sets, which is crucial for maintaining evaluation validity.
4. **Model Training**: We trained both a linear model (Logistic Regression) and a non-linear model (Decision Tree). I learned how algorithms dynamically search for optimal parameters (slopes/intercepts in Logistic Regression, split criteria in Decision Trees) to capture boundaries.
5. **Model Evaluation**: We computed overall accuracy, precision, recall, and F1-score. Learning to read the classification report was a breakthrough: I now understand that accuracy alone can be misleading, and we must check precision and recall depending on the cost of false positives vs. false negatives.
6. **Model Interpretation**: Visualizing the **Confusion Matrix** bridged the gap between raw scores and clinical evaluation. It clearly mapped out which classes were successfully classified and where the models made specific misclassifications (e.g., confusing cultivar 1 with cultivar 2).

## 3. Comparative Analysis: Supervised vs. Unsupervised vs. Reinforcement Learning

The lab provided a clear comparative framework for the three main paradigms:

- **Supervised Learning**: This clicked as the paradigm where the data is fully labeled (possessing both input $X$ and target $y$). The training process is structured around minimizing prediction error against this "ground truth" answer key. Our wine classification task was a clear example of this.
- **Unsupervised Learning**: The key difference here is the absence of labels ($y$). The model must act as an explorer, discovering latent patterns, groupings, or clusters solely from the features ($X$). This paradigm is powerful for exploratory work where categories are unknown.
- **Reinforcement Learning**: This paradigm is distinct because it does not rely on static historical datasets. Instead, it is dynamic and agent-centric, where an agent learns an optimal policy by taking actions in an environment to maximize cumulative rewards. It is the closest to how humans learn physical skills through trial and error.

## 4. Real-World Applications & Industry Connections

In the financial industry, where I am interested in applying machine learning, the concepts from this lab are directly applicable to **Credit Card Fraud Detection**:
- **ML Type**: Supervised Classification.
- **Data Needed**: Timestamps, amounts, location, merchant, user velocity, billing distance, and a binary label indicating fraud history.
- **Workflow**: Preprocess transaction logs $\rightarrow$ extract behavioral features $\rightarrow$ split data chronologically $\rightarrow$ train a classifier $\rightarrow$ evaluate using high-recall thresholds (to minimize missed fraud) $\rightarrow$ deploy for real-time transaction scoring.

## 5. Challenges Faced and Future Questions

The most challenging aspect was feature scaling and its implications on Logistic Regression. Logistic Regression relies on gradient-based solvers or linear combinations, which means features on widely different scales (e.g., proline ranging from 278 to 1680 vs. malic acid from 0.74 to 5.8) can bias the model's coefficients. In my next steps, I want to explore how applying standard scaling (`StandardScaler`) alters the weights of Logistic Regression and how to deal with highly imbalanced class distributions in real-world settings.
