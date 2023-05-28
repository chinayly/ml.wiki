\documentclass{article}

% if you need to pass options to natbib, use, e.g.:
% \PassOptionsToPackage{numbers, compress}{natbib}
% before loading nips_2017
%
% to avoid loading the natbib package, add option nonatbib:
% \usepackage[nonatbib]{nips_2017}

\usepackage[final]{nips_2017}

% to compile a camera-ready version, add the [final] option, e.g.:
% \usepackage[final]{nips_2017}

\usepackage[utf8]{inputenc} % allow utf-8 input
\usepackage[T1]{fontenc}    % use 8-bit T1 fonts
\usepackage{hyperref}       % hyperlinks
\usepackage{url}            % simple URL typesetting
\usepackage{booktabs}       % professional-quality tables
\usepackage{amsfonts}       % blackboard math symbols
\usepackage{nicefrac}       % compact symbols for 1/2, etc.
\usepackage{microtype}      % microtypography
\usepackage{wrapfig}
\usepackage{float}                  
\usepackage{subfig}
\usepackage{overpic} 
\usepackage{amsmath}
\usepackage{amsfonts}

\title{AMP®-Parkinson's Disease Progression Prediction}

% The \author macro works with any number of authors. There are two
% commands used to separate the names and addresses of multiple
% authors: \And and \AND.
%
% Using \And between authors leaves it to LaTeX to determine where to
% break the lines. Using \AND forces a line break at that point. So,
% if LaTeX puts 3 of 4 authors names on the first line, and the last
% on the second line, try using \AND instead of \And before the third
% author name.

\author{
  Peng Xiyue\\
  2020533193\\
  \texttt{pengxy1@shanghaitech.edu.cn} \\
  %% examples of more authors
  \And
  Yang Liyu \\
    2020533162\\
  \texttt{yangly2@shanghaitech.edu.cn} \\
  \And
  Hu Jintian \\
  2020533167\\
  \texttt{hujt@shanghaitech.edu.cn} \\
  %% \And
  %% Coauthor \\
  %% Affiliation \\
  %% Address \\
  %% \texttt{email} \\
  %% \And
  %% Coauthor \\
  %% Affiliation \\
  %% Address \\
  %% \texttt{email} \\
}

\begin{document}
% \nipsfinalcopy is no longer used

\maketitle

\begin{abstract}
    %TODO
  % The abstract paragraph should be indented \nicefrac{1}{2}~inch
  % (3~picas) on both the left- and right-hand margins. Use 10~point
  % type, with a vertical spacing (leading) of 11~points.  The word
  % \textbf{Abstract} must be centered, bold, and in point size 12. Two
  % line spaces precede the abstract. The abstract must be limited to
  % one paragraph
\end{abstract}

\section{INTRODUCTION}
In this project our team try to join the competition \textbf{AMP®-Parkinson's Disease Progression Prediction} \cite{amp-parkinsons-disease-progression-prediction} which is aim to solve the out of sample detection in the deep ocean. The introduction of the competition are as follows:

%TODO: 比赛背景介绍
Parkinson’s disease (PD) is a disabling brain disorder that affects movements, cognition, sleep, and other normal functions. Unfortunately, there is no current cure—and the disease worsens over time. It's estimated that by 2037, 1.6 million people in the U.S. will have Parkinson’s disease, at an economic cost approaching \$80 billion. Research indicates that protein or peptide abnormalities play a key role in the onset and worsening of this disease. Gaining a better understanding of this—with the help of data science—could provide important clues for the development of new pharmacotherapies to slow the progression or cure Parkinson’s disease.

The goal of this competition is to predict MDS-UPDR scores, which measure progression in patients with Parkinson's disease. The Movement Disorder Society-Sponsored Revision of the Unified Parkinson's Disease Rating Scale (MDS-UPDRS) is a comprehensive assessment of both motor and non-motor symptoms associated with Parkinson's. You will develop a model trained on data of protein and peptide levels over time in subjects with Parkinson’s disease versus normal age-matched control subjects.

\section{DATA SET}
% TODO: 数据集介绍
The dataset contains the following files:

\textbf{train\_peptides.csv}: Mass spectrometry data at the peptide level. Peptides are the component subunits of proteins.
\begin{itemize}
    \item \texttt{visit\_id}: ID code for the visit.
    \item \texttt{visit\_month}: The month of the visit, relative to the first visit by the patient.
    \item \texttt{patient\_id}: An ID code for the patient.
    \item \texttt{UniProt}: The UniProt ID code for the associated protein. There are often several peptides per protein.
    \item \texttt{Peptide}: The sequence of amino acids included in the peptide. See this table for the relevant codes. Some rare annotations may not be included in the table. The test set may include peptides not found in the train set.
    \item \texttt{PeptideAbundance}: The frequency of the amino acid in the sample.
\end{itemize}

\textbf{train\_proteins.csv}: Protein expression frequencies aggregated from the peptide level data.
\begin{itemize}
    \item \texttt{visit\_id}: ID code for the visit.
    \item \texttt{visit\_month}: The month of the visit, relative to the first visit by the patient.
    \item \texttt{patient\_id}: An ID code for the patient.
    \item \texttt{UniProt}: The UniProt ID code for the associated protein. There are often several peptides per protein. The test set may include proteins not found in the train set.
    \item \texttt{NPX}: Normalized protein expression. The frequency of the protein's occurrence in the sample. May not have a 1:1 relationship with the component peptides as some proteins contain repeated copies of a given peptide.
\end{itemize}

\textbf{train\_clinical\_data.csv}:
\begin{itemize}
    \item \texttt{visit\_id}: ID code for the visit.
    \item \texttt{visit\_month}: The month of the visit, relative to the first visit by the patient.
    \item \texttt{patient\_id}: An ID code for the patient.
    \item \texttt{updrs\_[1-4]}: The patient's score for part N of the Unified Parkinson's Disease Rating Scale. Higher numbers indicate more severe symptoms. Each sub-section covers a distinct category of symptoms, such as mood and behavior for Part 1 and motor functions for Part 3.
    \item \texttt{upd23b\_clinical\_state\_on\_medication}: Whether or not the patient was taking medication such as Levodopa during the UPDRS assessment. Expected to mainly affect the scores for Part 3 (motor function). These medications wear off fairly quickly (on the order of one day) so it's common for patients to take the motor function exam twice in a single month, both with and without medication.
 \end{itemize}

 \textbf{supplemental\_clinical\_data.csv}: linical records without any associated CSF samples. This data is intended to provide additional context about the typical progression of Parkinsons. Uses the same columns as \textbf{train\_clinical\_data.csv}.

 \textbf{example\_test\_files/}: Data intended to illustrate how the API functions. Includes the same columns delivered by the API (ie no updrs columns).


\section{PROBLEM DEFINITION}
%TODO: 问题定义介绍
% 
In the Kaggle competition we participated in, known as "AMP Parkinson's Disease Progression Prediction," the primary goal is to predict the progression of Parkinson's disease in patients. This is mainly measured by a scoring system known as the MDS-UPDRS, the Movement Disorder Society-Sponsored Revision of the Unified Parkinson's Disease Rating Scale. It's a comprehensive method for assessing both motor and non-motor symptoms associated with Parkinson's disease.

In this competition, we are tasked with developing a model based on data of protein and peptide levels over time in subjects with Parkinson's disease versus normal age-matched control subjects. Through this competition, I aspire to contribute important breakthrough information about which molecules change as Parkinson's disease progresses.

Parkinson's disease (PD) is a debilitating brain disorder that affects movements, cognition, sleep, and other normal functions. Regrettably, there is currently no cure, and the disease worsens over time. It's estimated that by 2037, 1.6 million people in the U.S. will be afflicted with Parkinson's disease, imposing an economic cost of around \$ 80 billion. Research indicates that protein or peptide abnormalities play a pivotal role in the onset and worsening of this disease. With the aid of data science, I hope to gain a better understanding of this, which could provide crucial insights for the development of new pharmacotherapies to slow the progression or even cure Parkinson's disease.

The competition is hosted by the Accelerating Medicines Partnership Parkinson's Disease (AMP PD), a public-private partnership managed through the Foundation of the National Institutes of Health (FNIH). This partnership has created the AMP PD Knowledge Platform, which includes a deep molecular characterization and longitudinal clinical profiling of Parkinson's disease patients, with the goal of identifying and validating diagnostic, prognostic, and disease progression biomarkers for Parkinson's disease.

We hope our work will contribute to the search for a cure for Parkinson's disease, which would alleviate the significant suffering and medical expenses of those afflicted. Through this competition, I aim to help uncover key information about the progression of Parkinson's disease, contributing to new treatment methods, alleviating patient suffering, reducing medical costs, and thereby making a profound impact on society.

Based on the provided dataset description, our task is to predict the progression of Parkinson's Disease (PD) using protein abundance data derived from cerebrospinal fluid (CSF) samples collected from several hundred patients. This is a time-series code competition, requiring the use of Kaggle's time-series API for receiving test set data and making predictions.

\noindent The data we need to train with includes the following:

\begin{enumerate}
    \item \texttt{train\_peptides.csv} file: This file contains mass spectrometry data at the peptide level. Peptides are the component subunits of proteins. The main fields in the file include:
    \begin{itemize}
        \item \texttt{visit\_id}: ID code for the visit.
        \item \texttt{visit\_month}: The month of the visit, relative to the first visit by the patient.
        \item \texttt{patient\_id}: An ID code for the patient.
        \item \texttt{UniProt}: The UniProt ID code for the associated protein.
        \item \texttt{Peptide}: The sequence of amino acids included in the peptide.
        \item \texttt{PeptideAbundance}: The frequency of the amino acid in the sample.
    \end{itemize}
    
    \item \texttt{train\_proteins.csv} file: This is a file of protein expression frequencies aggregated from the peptide level data. The main fields are the same as in the \texttt{train\_peptides.csv} file, but it includes an additional field \texttt{NPX} for normalized protein expression, indicating the frequency of the protein's occurrence in the sample.

    \item \texttt{train\_clinical\_data.csv} file: This file contains clinical data. The main fields include:
    \begin{itemize}
        \item \texttt{visit\_id}: ID code for the visit.
        \item \texttt{visit\_month}: The month of the visit, relative to the first visit by the patient.
        \item \texttt{patient\_id}: An ID code for the patient.
        \item \texttt{updrs\_[1-4]}: The patient's score for part N of the Unified Parkinson's Disease Rating Scale. Higher numbers indicate more severe symptoms.
        \item \texttt{upd23b\_clinical\_state\_on\_medication}: Indicates whether the patient was taking medication such as Levodopa during the UPDRS assessment.
    \end{itemize}
\end{enumerate}

\noindent Based on these data, we need to build a model, where the inputs are the protein abundance data and clinical data, and the output is the predicted Unified Parkinson's Disease Rating Scale (UPDRS) scores. The goal of the model is to find the relationship between the protein abundance data and the progression of Parkinson's Disease (represented by UPDRS scores) and to be able to predict the progression of Parkinson's Disease based on new protein abundance data.


\section{METHOD OF EVALUATION}
%TODO: 评测算法介绍
At first, the scoring metric for this competition is Symmetric Mean Absolute Percentage Error (SMAPE). SMAPE is a measure of accuracy based on percentage or relative errors. It is defined as:

\[
\text{SMAPE} = \frac{200}{n} \sum_{t=1}^{n} \frac{|F_{t}-A_{t}|}{|A_{t}|+|F_{t}|}
\]

In the above equation, $A_{t}$ represents the actual value, and $F_{t}$ is the forecast value. The absolute difference between $A_{t}$ and $F_{t}$ is divided by the sum of the absolute values of the actual value $A_{t}$ and the forecast value $F_{t}$. The result of this calculation is summed for every fitted point $t$ and then divided by the number of fitted points $n$.

However, directly using SMAPE is a little awkward. If both $A_{t}$ and $F_{t}$ are 0, then the $t$'th term in the summation is undefined. Therefore, the host of this competition changed the scoring meric to SMAPE-plus-1 (SMAPEP1), which adds $1$ to every actual value and forecast value:

\[
\text{SMAPEP1} = \frac{200}{n} \sum_{t=1}^{n} \frac{|F_{t}-A_{t}|}{|A_{t}+1|+|F_{t}+1|}
\]


In the context of the competition, for each patient visit where a protein/peptide sample was taken, we are required to estimate both the UPDRS scores for that visit and predict the scores for any potential visits 6, 12, and 24 months later. The SMAPEP1 is then computed between these predicted and actual UPDRS scores. Predictions for any visits that didn't ultimately take place are ignored. This scoring rule is designed to ensure that models do not peek forward in time and are evaluated fairly based on their ability to accurately forecast future UPDRS scores.

\section{DATA ANALYSIS}
%TODO: 数据分析（相关性之类的）和特征提取

There are a huge number of peptides in the dataset. If all the peptides are used as independent variables, the model will not be able to predict the target variables effectively. The model will be too complicate. Moreover, strong correlation between independent variables causes multicollinearity. Thus, we have to select independent variables. Here, we focus on features selection to improve the model fitness.

We use \texttt{LGBMRegressor} to get the feature importance for updrs 1 to 4, the results can see as fig.~\ref{fig:fimp}

\begin{figure}[H]
    \centering
    \subfloat[Feature importances (top-10) for updrs\_1 model]{\includegraphics[width=.45\columnwidth]{img/imp_1.png}}\hspace{5pt}
    \subfloat[Feature importances (top-10) for updrs\_2 model]{\includegraphics[width=.45\columnwidth]{img/imp_2.png}}\\
    \subfloat[Feature importances (top-10) for updrs\_3 model]{\includegraphics[width=.45\columnwidth]{img/imp_3.png}}\hspace{5pt}
    \subfloat[Feature importances (top-10) for updrs\_4 model]{\includegraphics[width=.45\columnwidth]{img/imp_4.png}}
    \caption{feature importances (top-10)}
    \label{fig:fimp}
\end{figure}

We find the inoformation of month is the most importance feature for all updrs 1 to 4, which is far ahead of protein characteristics. Therefore, we shold pay more attention on the month information and use protein and peptide information for fine-tuning.


\section{ATTEMPTED MODELS AND EXPERIMENT RESULTS}
%TODO: 相关算法的介绍（趋势回归、LASSAO、MLP等）
%实验方法，参数，结果

We can model the goal of this competition as follows: for each UPDRS score, build a model to predict it by month, protein and peptide features. Then we read the data files and generate four train datasets. For each train dataset $\mathcal{D}=\{\mathbf{X},\mathbf{y}\}$,
\begin{itemize}
    \item $\mathbf{X}\in\mathbb{R}^{N\times d}$ contains month, protein and peptide features, and a constant feature $1$ for simplification in linear models.
    \item $\mathbf{y}\in\mathbb{R}^{N}$ is the target UPDRS scores.
\end{itemize}

\subsection{SMAPEP1-LOSS GRADIENT DESCENT}

The competition uses a special metric SMAPEP1 to evaluate our prediction accuracy. Therefore we firstly tried to directly optimize SMAPEP1 as the target loss function by gradient descent method. The hypothesis is that $y_i$ is linear to $\mathbf{x}_i$. The parameters are $\mathbf{w}\in\mathbb{R}^{d}$.

\begin{align*}
\hat{y}_i= & \mathbf{w}^T\mathbf{x}_i\\
L(\mathbf{w})= & \frac{200}{N}\sum_{i=1}^{N}\frac{|\hat{y}_i-y_i|}{\hat{y}_i+y_i+2}\\
\frac{\partial L(\mathbf{w})}{\partial w_j}= & \frac{200}{N}\sum_{i=1}^{N}\frac{(\operatorname{sign}(\hat{y}_i-y_i)(\hat{y}_i+y_i+2)-|\hat{y}_i-y_i|)x_{ij}}{(\hat{y}_i+y_i+2)^2}
\end{align*}
where we suppose $\frac{\partial |x|}{\partial x}(0)=0$. This is equivalent to use a subgradient at where the gradient does not exist.

We implemented a gradient descent algorithm to solve it. We set the initial $\mathbf{w}=\mathbf{0}$ and ran our algorithm. However $\mathbf{w}$ failed to converge. This may imply that using subgradient to substitute gradient is not rigorous.

After that, we tried to make some modifications to the hypothesis:
\begin{align*}
\hat{y}_i= & C\sigma(\mathbf{w}^T\mathbf{x}_i)\\
L(\mathbf{w})= & \frac{200}{N}\sum_{i=1}^{N}\frac{|\hat{y}_i-y_i|}{\hat{y}_i+y_i+2}\\
\frac{\partial L(\mathbf{w})}{\partial w_j}(\mathbf{w})= & \frac{200}{N}\sum_{i=1}^{N}\frac{(\operatorname{sign}(\hat{y}_i-y_i)(\hat{y}_i+y_i+2)-|\hat{y}_i-y_i|)\hat{y}_i(1-\frac{\hat{y}_i}{C})x_{ij}}{(\hat{y}_i+y_i+2)^2}
\end{align*}

where $\sigma(x)=\frac{1}{1+\exp(-x)}$ and $C>0$ is a constant. $\hat{y}_i= C\sigma(\mathbf{w}^T\mathbf{x}_i)$ restricts the value range of $\hat{y}_i$ to $(0, C)$.

In this algorithm, $\mathbf{w}$ finally converges. The SMAPEP1 score on the \texttt{updrs\_1} train data is around $60$.

\subsection{WEIGHTED LINEAR/LASSO REGRESSION}

In fact, gradient descent is not a good approach to globally minimize the SMAPEP1 loss, because it is even not a convex loss function. 

To make the function convex, we can approximate the SMAPEP1 loss by
\begin{align*}
\hat{y}_i= & \mathbf{w}^T\mathbf{x}_i\\
L(\mathbf{w})= & \frac{200}{N}\sum_{i=1}^{N}\frac{|\hat{y}_i-y_i|}{2y_i+2}
\end{align*}
This is equivalent to the weighted linear regression with mean absolute error (MAE) loss, where the weight of $\mathbf{x}_i$ is $\frac{1}{2y_i+2}$. Another commonly used loss function for linear regression is the mean squared error (MSE) loss.

Then we tried the weighted linear regression with MAE and MSE loss seperately. The performance on the train data of MSE is better than MAE. However, The performance of MSE still have no much progress than the model in 6.1.

Another serious problem is overfitting. There are more than $200$ features but only about $1000$ data for each dataset. The hypothesis set with more than $200$ parameters is likely too large. Therefore we need to reduce the number of features.

In linear models, Least Absolute Shrinkage and Selection Operator (LASSO) has the ability to perform feature selection.
\begin{align*}
\hat{y}_i= & \mathbf{w}^T\mathbf{x}_i\\
L(\mathbf{w})= & \frac{1}{N}\sum_{i=1}^{N}(\hat{y}_i-y_i)^2+\lambda||\mathbf{w}||_1
\end{align*}
We tried LASSO and select the best hyperparameter $\lambda$ by k-fold cross validation with $k=3$. The SMAPEP1 score on the \texttt{updrs\_[1-4]} train data are $55.75, 71.09, 68.46, 75.74$.


\subsection{REGRESSION NESTED IN ZERO-NONZERO CLASSIFICATION}



\subsection{ALL-IRRELEVANT-FEATURE HYPOTHESIS BASED ON BINOMIAL DISTRIBUTION MODEL}



\subsection{FINAL SUBMISSION: MONTH-ONLY REGRESSION WITH PROTEIN-TUNED SHIFT}



\section{COMPETITION SCORE AND CONCLUSION}
%TODO: 最终比赛的效果
\subsection{Performance}

Initially, our model was tested on the public leaderboard, which constituted 13\% of the total dataset. Our model performed exceptionally well, achieving SMAPEP1 score of 55.5. This result placed us 55th out of a total of 1,805 participating teams, highlighting the robustness and effectiveness of our predictive model.

Upon the competition's conclusion, the final evaluation was conducted on the complete dataset. Despite the increase in competition and the complexity of the larger dataset, our model continued to display remarkable predictive power. We secured the 83rd position out of 1,805 teams in the final ranking, earning us a coveted silver medal. This recognition is a testament to our rigorous methodology and our team's capability to develop accurate and reliable predictive models.

\subsection{Learnings and Reflections}

This competition was an enriching journey of learning and growth. It provided us with invaluable insights into the intricacies of working with complex biological data and predicting disease progression, particularly in the context of Parkinson's disease. 

Our approach emphasized the importance of effective feature engineering and selection in improving the predictive power of our model. We learned to navigate the challenges of dealing with time-series data and the need for careful handling of potential biases that can arise from peeking forward in time.

The competition also underscored the importance of collaboration, iterative improvement, and continuous learning. Our team's synergy, combined with a relentless pursuit of excellence, enabled us to continually refine our model and ultimately achieve a high-ranking position.

Looking forward, we are excited to apply the lessons learned from this competition to future challenges. We are more motivated than ever to continue honing our data science skills and creating impactful solutions for complex real-world problems. This journey has reinforced our belief in the power of data science to drive forward our understanding of diseases like Parkinson's and contribute meaningfully to the field of medical research.

\bibliographystyle{IEEEtran}
\bibliography{ref}

\end{document}
