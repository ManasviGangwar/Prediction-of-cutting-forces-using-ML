
# Turning Force Prediction Using Mechanistic and Machine Learning Models

A comparative study of cutting-force prediction in CNC turning using experimental data, mechanistic models, statistical regression, machine learning, and physics–ML hybrid approaches.

**Course:** ME361 – Secondary Manufacturing Processes  
**Department:** Mechanical Engineering, IIT Kanpur  
**Project Date:** November 2026

---

## 1. Project Overview

Cutting forces generated during turning influence tool wear, surface finish, dimensional accuracy, power consumption, and machining stability. Predicting these forces from machining conditions is important for understanding and improving manufacturing processes.

This project focuses on experimentally determining cutting-force coefficients and developing predictive models for CNC turning. Experiments were conducted on Aluminium 7050 alloy, with cutting speed, feed rate, and depth of cut considered as the primary input parameters.

Multiple modelling approaches were investigated, ranging from conventional machining equations to machine learning algorithms and hybrid physics–ML models. The objective was to compare their predictive performance and identify the most suitable approach for each force component, particularly when working with a limited experimental dataset.

## 2. Objectives

- Design an experimental plan that provides sufficient coverage of machining parameters while minimizing the number of experiments.
- Determine cutting-force coefficients from experimental measurements.
- Process dynamometer readings to remove baseline errors and extract average cutting forces.
- Develop predictive models for all three cutting-force components.
- Compare mechanistic, statistical, machine learning, and hybrid modelling approaches.
- Identify the most suitable model for predicting each force component.

## 3. Experimental Setup

The experiments were conducted using the following setup:

| Component | Specification |
|---|---|
| CNC Machine | AceMicromatic |
| Workpiece | Aluminium 7050 alloy |
| Tool Holder | SECO SCLCR2020K12 |
| Insert | SECO CCGT120408F-AL, KX |
| Dynamometer | Kistler three-component piezoelectric dynamometer |
| Data Acquisition | National Instruments DAQ card |
| Lubrication | Dry machining |

### Machining Parameters

The following three parameters were varied during experimentation:

- Cutting speed ($v_c$)
- Feed rate ($f$)
- Depth of cut ($a_p$)

Initially, experiments were conducted by varying the feed rate while keeping the other parameters constant. Subsequently, an augmented Design of Experiments (DoE) approach was adopted to extend the coverage across different cutting speeds and depths of cut.

A total of **36 experimental observations** were collected:

- 32 observations were used for model development.
- 4 observations were reserved for testing.
- One experimental condition was repeated across two different days to examine variations in measured forces.

## 4. Data Preprocessing

Raw dynamometer readings contained baseline offsets that needed to be corrected before extracting the cutting forces.

The preprocessing procedure involved:

1. Identifying the time interval corresponding to active cutting.
2. Correcting baseline offsets in the three force channels.
3. Extracting the portion of the signal corresponding to active machining.
4. Calculating the average force over the cutting interval.
5. Preparing the processed measurements for model development.

## 5. Modelling Approaches

A total of **22 predictive models** were investigated across four broad categories.

### 5.1 Mechanistic Models

These models represent cutting forces using relationships derived from machining mechanics and experimentally determined coefficients.

The models investigated were:

- Classical Victor–Kienzle Model
- Extended Victor–Kienzle Model
- Edge-Force Kienzle Model
- Linear Edge-Force Model
- Speed-Dependent Linear Edge-Force Model
- Generalized Edge–Kienzle Model

These formulations account for the effects of cutting speed, feed rate, depth of cut, chip formation, and cutting-edge forces.

### 5.2 Statistical Regression Models

The following statistical approaches were investigated:

- Multiple Linear Regression
- Quadratic Response Surface Methodology (RSM)
- Ridge-Regularized RSM
- Log-Feed Ridge RSM
- Huber Robust RSM

These models were used to represent linear and nonlinear relationships between machining parameters and measured cutting forces.

### 5.3 Machine Learning Models

The following machine learning algorithms were compared:

- Support Vector Regression (SVR)
- Gaussian Process Regression (GPR)
- K-Nearest Neighbours Regression (KNN)
- Random Forest
- Extra Trees
- Gradient Boosting
- XGBoost
- Multi-Layer Perceptron (MLP)

These models were investigated for their ability to capture nonlinear relationships and interactions between machining parameters.

### 5.4 Physics–Machine Learning Hybrid Models

Hybrid Kienzle–GPR models were developed by combining mechanistic predictions with machine learning-based residual correction.

The residual was calculated as:

$$
r_i = F_{i,\mathrm{measured}} - F_{i,\mathrm{mechanistic}}
$$

The final hybrid prediction was obtained by adding the GPR-predicted residual to the mechanistic model prediction:

$$F_{\mathrm{hybrid}}(x) = F_{\mathrm{mechanistic}}(x) + r_{\mathrm{GPR}}(x)$$

Both Edge-Force Kienzle and Extended Kienzle formulations were investigated as the mechanistic baseline.

The objective was to examine whether machine learning could capture the remaining errors in conventional physics-based predictions.

## 6. Model Evaluation Methodology

The 32 development observations were evaluated using **5-fold cross-validation**, followed by testing on the four reserved observations.

The following evaluation metrics were considered:

- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- Coefficient of Determination ($R^2$)
- Median Absolute Error (MedAE)
- Weighted Absolute Percentage Error (WAPE)
- Prediction Bias
- Depth-Balanced MAE

### Primary Selection Metric: Depth-Balanced MAE

Since the dataset contained unequal numbers of observations at different depths of cut, Depth-Balanced MAE was used as the primary model-selection criterion.

It assigns equal importance to the three investigated depth levels (0.5 mm, 1.0 mm, and 1.5 mm), irrespective of their sample sizes.

Other metrics were used to evaluate prediction accuracy, error magnitude, and model consistency.

## 7. Results and Discussion

The comparison showed that the best-performing model differed across the three cutting-force components.

### 7.1 Best Models from Cross-Validation

| Force Component | Selected Model | Depth-Balanced MAE (N) |
|---|---|---:|
| Radial Force ($F_r$) | GPR – Matérn 1.5 Kernel | 3.969 |
| Principal Cutting Force ($F_f$) | Gradient Boosting | 6.776 |
| Feed Force ($F_t$) | Edge-Force Kienzle | 8.066 |

### 7.2 Performance on Reserved Test Data

| Force Component | Model | MAE (N) | RMSE (N) | $R^2$ |
|---|---|---:|---:|---:|
| Radial Force ($F_r$) | GPR | 6.453 | 7.475 | 0.902 |
| Principal Cutting Force ($F_f$) | Gradient Boosting | 7.164 | 8.455 | 0.692 |
| Feed Force ($F_t$) | Edge-Force Kienzle | 5.817 | 7.606 | 0.750 |

### 7.3 Key Observations

- Gaussian Process Regression with a Matérn 1.5 kernel achieved the best performance for radial-force prediction.
- Gradient Boosting performed best for the principal cutting-force component.
- The Edge-Force Kienzle model gave the best predictions for the feed-force component.
- More complex neural network models did not consistently outperform simpler algorithms, particularly with the limited dataset.
- Hybrid physics–ML models did not outperform the best standalone mechanistic or machine learning models.
- The results indicate that greater model complexity does not necessarily translate into better predictive accuracy.
- Tool wear and experimental variability had a noticeable influence on the measured cutting forces.

### 7.4 Selected Model Formulations

**Gaussian Process Regression for Radial Force**

The selected GPR model used a Matérn 1.5 covariance kernel:

$$
k(r)=\sigma_f^2(1+\sqrt{3}r)e^{-\sqrt{3}r}
$$

The model provided an $R^2$ value of 0.902 on the reserved test observations.

**Gradient Boosting for Principal Cutting Force**

The selected model consisted of 110 regression trees with a learning rate of 0.055 and a maximum tree depth of 2.

**Edge-Force Kienzle Model for Feed Force**

The selected mechanistic model was:

$$
F_t = a_p \left[
14.7950
\left(\frac{v_c}{200}\right)^{0.8082}
\left(\frac{f}{0.12}\right)^{1.3751}
+
2.7974
\left(\frac{v_c}{200}\right)^{-0.9149}
\right]
$$

This formulation separates the chip-formation contribution from the additional cutting-edge force contribution.

## 8. Limitations

The results should be interpreted in the context of the experimental dataset and its limitations.

- The dataset was relatively small, containing only 36 observations.
- Only four observations were available for independent testing.
- Limited repeated experiments made it difficult to quantify experimental variability reliably.
- Tool wear between experimental sessions potentially influenced measured forces.
- Unequal distribution of observations across depth-of-cut levels limited parameter coverage.
- Model performance outside the investigated machining ranges has not been established.
- Complex models did not consistently outperform simpler approaches.

## 9. Future Scope

Potential improvements and extensions include:

- Expanding the experimental dataset across a wider range of machining conditions.
- Conducting repeated experiments under identical conditions.
- Standardizing dynamometer calibration and signal-processing procedures.
- Incorporating tool geometry and wear measurements into predictive models.
- Improving mechanistic formulations by accounting for chip thickness, ploughing, and tool geometry.
- Investigating multi-output models to predict all three force components simultaneously.
- Exploring physics-informed machine learning approaches to improve generalization with limited experimental data.
- Validating models using new experiments across different machining sessions and workpiece conditions.

## 10. Conclusion

This project involved the experimental determination of cutting-force coefficients and the development and comparison of 22 predictive models for CNC turning.

By combining conventional machining equations, statistical regression, machine learning, and hybrid physics–ML approaches, the study demonstrated that the most suitable predictive model depends on the force component and the characteristics of the available dataset.

The results showed that mechanistic models and relatively simple machine learning algorithms can provide competitive predictions, while more complex models do not necessarily offer better performance.

The study also highlighted the importance of experimental consistency, physical interpretability, and careful validation when developing predictive models for manufacturing processes.



---

*This project was carried out as part of ME361 – Secondary Manufacturing Processes at the Department of Mechanical Engineering, IIT Kanpur.*
