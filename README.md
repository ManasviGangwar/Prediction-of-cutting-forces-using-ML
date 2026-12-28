# Prediction-of-cutting-forces-using-ML
Turning Force Prediction Using Mechanistic and Machine Learning Models
A comparative study of experimental cutting-force prediction in CNC
turning using machining-mechanics models, statistical regression,
machine learning, and physics--ML hybrid models.

Course: ME361 -- Secondary Manufacturing Processes
Department: Mechanical Engineering, IIT Kanpur
Project period: November 2026
Project Overview
Cutting forces generated during turning affect tool wear, surface
finish, dimensional accuracy, power consumption, and machining
stability. Predicting these forces from machining conditions can help
explain process behaviour and support better process planning.

In this project, we conducted CNC turning experiments on Aluminium 7050
and used the measured force data to develop and compare predictive
models. The input variables were cutting speed, feed rate, and depth of
cut. Separate models were developed for the three measured force
components.

The central question was whether conventional physics-based machining
equations, data-driven models, or a combination of both could provide
the most reliable predictions with a relatively small experimental
dataset.
Objectives
- Plan experiments that cover the machining parameters without
  requiring an unnecessarily large number of trials.
- Measure the three cutting-force components during turning.
- Process dynamometer signals to correct baseline offsets and extract
  average forces during cutting.
- Fit mechanistic, statistical, machine-learning, and hybrid
  predictive models.
- Compare model performance using cross-validation and reserved test
  observations.
- Identify the most suitable model for each force component.
Experimental Setup
  Item               Specification
  Machine            AceMicromatic CNC turning machine
Workpiece          Aluminium 7050 alloy
Tool holder        SECO SCLCR2020K12
Insert             SECO CCGT120408F-AL, KX
Dynamometer        Kistler three-component piezoelectric dynamometer
Data acquisition   National Instruments DAQ card
Lubrication        Dry machining
Machining parameters
The three varied input parameters were:
- Cutting speed, (v_c)
- Feed rate, (f)
- Depth of cut, (a_p)
The initial experiments varied feed rate while keeping the other
parameters fixed. Further experiments used an augmented Design of
Experiments approach to extend coverage across cutting speeds and depths
of cut.

A total of 36 experimental observations were collected. 32
observations were used for model development and 4 observations
were reserved for testing. One condition was repeated across two
experimental days to examine variation between sessions.
Data Processing
The raw dynamometer signals contained baseline offsets. The force data
were processed by:
1. Identifying the time interval corresponding to active cutting.
2. Correcting baseline offsets in the force channels.
3. Extracting the cutting portion of each signal.
4. Calculating the average force over the cutting interval.
5. Preparing the processed measurements for model fitting and
   evaluation.
Modelling Approaches
We compared 22 predictive models across four broad categories.
1. Mechanistic models
These models represent cutting forces using relationships motivated by
machining mechanics:
- Classical Victor--Kienzle
- Extended Victor--Kienzle
- Edge-Force Kienzle
- Linear Edge-Force
- Speed-Dependent Linear Edge-Force
- Generalized Edge--Kienzle
The formulations account for effects such as chip formation and
cutting-edge forces.
2. Statistical regression models
- Multiple Linear Regression
- Quadratic Response Surface Methodology (RSM)
- Ridge-Regularized RSM
- Log-Feed Ridge RSM
- Huber Robust RSM
These models were used to represent linear and nonlinear relationships
between machining parameters and measured forces.
3. Machine-learning models
- Support Vector Regression (SVR)
- Gaussian Process Regression (GPR)
- K-Nearest Neighbours Regression
- Random Forest
- Extra Trees
- Gradient Boosting
- XGBoost
- Multi-Layer Perceptron (MLP)
These methods were compared for their ability to capture nonlinear
trends and interactions in the experimental data.
4. Physics--machine-learning hybrid models
Hybrid Kienzle--GPR models combined a mechanistic prediction with a
Gaussian Process model trained to predict the remaining error.

The residual was defined as:
\[
F\_{i,`\mathrm{mechanistic}`{=tex}} 
\]
The hybrid prediction was:
\[
F\_{`\mathrm{mechanistic}`{=tex}}(x) + r\_{`\mathrm{GPR}`{=tex}}(x) 
\]
The aim was to test whether a data-driven residual correction could
improve the predictions of a physics-based model.
Model Evaluation
The 32 development observations were evaluated using five-fold
cross-validation. The four reserved observations were used for final
testing.

The evaluation metrics included:
- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- Coefficient of determination ((R^2))
- Weighted Absolute Percentage Error (WAPE)
- Maximum absolute error
- Prediction bias
- Depth-balanced MAE
Depth-balanced MAE was used as the primary model-selection metric
because the number of observations was unequal across the investigated
depth-of-cut levels. It gives equal weight to the three depth levels
rather than allowing the most represented level to dominate the
comparison.
Results
The best model was different for each force component.
Best models from cross-validation
  Force component                   Selected model                 Depth-balanced MAE
  Radial force ((F_r))              GPR with Matérn 1.5 kernel                3.969 N
Principal cutting force ((F_f))   Gradient Boosting                         6.776 N
Feed force ((F_t))                Edge-Force Kienzle                        8.066 N
Performance on the four reserved test observations
  Force       Model                    MAE            RMSE          (R^2)
component                                                
  Radial      GPR                  6.453 N         7.475 N           0.902
force
((F_r))                                                  

  Principal   Gradient             7.164 N         8.455 N           0.692
cutting     Boosting
force
((F_f))                                                  
Feed force  Edge-Force           5.817 N         7.606 N           0.750
((F_t))     Kienzle
Main observations
- GPR with a Matérn 1.5 kernel gave the best radial-force prediction.
- Gradient Boosting performed best for the principal cutting force.
- The Edge-Force Kienzle model performed best for the feed-force
  component.
- The MLP did not outperform the simpler models on this small dataset.
- The hybrid physics--ML models did not outperform the best standalone
  models.
- The results indicate that model complexity alone does not guarantee
  better predictive accuracy.
Limitations
The results should be interpreted in light of the size and quality of
the experimental dataset:
- Only 36 observations were available, including four reserved test
  observations.
- The limited number of repeated trials makes it difficult to quantify
  experimental variability.
- Repeating a condition across two different days showed substantial
  variation, potentially associated with tool wear or setup
  differences.
- The distribution of observations was uneven across depth-of-cut
  levels.
- The models were evaluated only within the investigated machining
  ranges; performance outside those ranges has not been established.
Possible Future Work
- Collect more observations across machining conditions and repeat
  selected conditions to quantify variability.
- Standardize dynamometer calibration and signal-processing
  procedures.
- Record tool wear and tool geometry to investigate their influence on
  cutting forces.
- Improve mechanistic models by accounting for chip thickness,
  ploughing, and tool geometry.
- Investigate multi-output models that predict all three force
  components together.
- Explore physics-informed or hybrid approaches with validation
  designed to test generalization to new machining conditions.
Repository Contents
The project report and associated code, data, and result files are
maintained in this repository. Refer to the available files for the
implementation and supporting material.
Author
