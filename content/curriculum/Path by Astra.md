---
title: Path by Astra
description: A three-month study plan for testing which Vision Transformer features survive blur, with thesis options, papers and a subject index.
tags:
  - curriculum
  - computer-vision
  - machine-learning
---

**14 December 2026 – 13 March 2027** · 12 study weeks · 6 hours a week · 6 spare days

> [!question] Which features survive blur?
> DINOv2 gives me 384 numbers for each image. If I keep only 32, which works better under blur — PCA directions that capture variance or individual features selected using class labels?
>
> **Finish with** two figures, one reproducible experiment and a one-page thesis proposal. A close result is useful too.

[[#Twelve weeks|Weekly checklist]] · [[#Experiment design|Experiment]] · [[#Six paper cards|Papers]] · [[#Pick a thesis direction|Thesis options]] · [[#Resource library|Full library]]

**Start today · 30 minutes.** Open my [[blogs/Understading PCA|PCA notes]] and the [digits dataset](https://scikit-learn.org/stable/modules/generated/sklearn.datasets.load_digits.html). Predict which two digits will overlap in a two-component plot. Split the rows, fit PCA on training images and color the validation points by label. Save the plot and one surprise.

**Why this project?** It connects my PCA notebook and microDINO implementation with my [[notes/ipcv/Image Smoothing and Sharpening|image processing notes]]. I can learn PyTorch while testing a question about real Vision Transformer features.

## Twelve weeks

**Tue** · 1 h maths. **Thu** · 1 h coding. **Fri** · 1 h paper. **Sat** · 3 h experiment. **Sun** · off. On a busy week, keep Saturday and skip the reading.

### Month 1 · From variance to prediction

- [ ] **01 · 14 Dec** — Use [CS229 on PCA](https://cs229.stanford.edu/notes2020spring/cs229-notes10.pdf) to reconstruct one digit with 2, 8 and 32 components. Save the three images beside the original. Which change matters for telling a 3 from an 8?
- [ ] **02 · 21 Dec** — Use logistic regression from [CS229](https://cs229.stanford.edu/notes2020spring/cs229-notes1.pdf) to classify digits using all 64 pixels, then 2, 8 and 32 components. Tabulate variance retained and validation accuracy.
- [ ] **03 · 28 Dec** — Rebuild one result with Inria’s [pipeline](https://inria.github.io/scikit-learn-mooc/python_scripts/02_numerical_pipeline_scaling.html) and [cross-validation](https://inria.github.io/scikit-learn-mooc/python_scripts/02_numerical_pipeline_cross_validation.html) lessons. Refit PCA inside each training fold. Record mean accuracy and its spread across three folds.
- [ ] **04 · 4 Jan** — Trace one gradient in [micrograd](https://www.youtube.com/watch?v=VMj-3S1tku0), then train one [PyTorch linear layer](https://docs.pytorch.org/tutorials/beginner/basics/intro.html) on the digits. Plot the loss and explain one wrong prediction using the logits.

**Checkpoint** · Explain why preserving variance can preserve the background of an image while losing a stroke that distinguishes two digits.

### Month 2 · From a toy ViT to frozen features

- [ ] **05 · 11 Jan** — Compare microDINO’s four patches with a full [ViT](https://arxiv.org/abs/2010.11929). Run [DINOv2-small](https://huggingface.co/facebook/dinov2-small) on ten training images. Save token shapes and one class vector per image.
- [ ] **06 · 18 Jan** — Follow the [[#Experiment design|protocol]] to save the [CIFAR-10](https://www.cs.toronto.edu/~kriz/cifar.html) split and a grid of ten clean/blurred pairs. Cache the clean training vectors and both validation views. Fit the full classifier and count errors by class.
- [ ] **07 · 25 Jan** — Fit PCA, rank individual channels and draw five random subsets. Train a fresh classifier for each. Make a validation table with clean accuracy, blurred accuracy and the drop for every method.
- [ ] **08 · 1 Feb** — Inspect up to five prediction flips. Rerun from saved features, check paired IDs and lock the comparison. Pick one [[#Pick a thesis direction|thesis direction]] to discuss.

**Checkpoint** · Recreate the validation table in one run. If accuracy with all 384 features is near chance (10%), check labels, preprocessing and class tokens.

### Month 3 · From a result to a proposal

- [ ] **09 · 8 Feb** — Run the locked comparison once on the test pairs. Save per-image predictions. **Figure 1** shows clean and blurred accuracy for all four methods, with all five random runs visible.
- [ ] **10 · 15 Feb** — Estimate the paired difference and its uncertainty. **Figure 2** shows which classes lose the most accuracy after blur. Show disagreements and a shared failure if available.
- [ ] **11 · 22 Feb** — Write one page with the question, closest paper, difference in setup, result, limitation and one follow-up. Include a sentence saying what evidence would change the conclusion.
- [ ] **12 · 1 Mar** — Rebuild both figures from the saved predictions. Add data IDs, model revision, environment, seeds and run steps to the README. Rehearse a five-minute explanation and prepare the supervisor question below.

**8–13 March** · Catch up or revise after feedback. Stop at one dataset, one encoder and one corruption for this pilot.

## Experiment design

**Main comparison** · Subtract ranked-channel accuracy from PCA accuracy on the same blurred test images. A positive gap favors PCA. Compare clean scores too. A model close to chance has little room to fall.

> [!info]- Data, controls and how to calculate the result
> **Images.** Use seed 42. For each of ten classes, draw 100 training and 20 disjoint validation images from the official training split. Reserve 50 per class from the official test split. Keep each original and its blurred copy together. Train only on clean images. Apply one Gaussian blur with a 5 × 5 kernel and σ = 1 pixel at 32 × 32, before resizing. Use identical remaining preprocessing for both views.
>
> **Encoder.** Use [DINOv2 ViT-S/14](https://github.com/facebookresearch/dinov2/blob/main/MODEL_CARD.md) in evaluation mode with gradients off. At 224 × 224, the 16 × 16 patch grid gives 256 patch tokens plus one class token. Save the final class token with image ID and label. Feed the cached vectors to the classifiers. If extraction is slow, batch it over several sessions. Use the digits study as a fallback and label it as such if the model remains unavailable.
>
> **Four representations.** Keep all 384 features as a reference. For PCA-32, center on the training mean and keep 32 principal components without whitening. For ranked-32, keep the 32 original channels with the largest training-label [ANOVA F scores](https://scikit-learn.org/stable/modules/generated/sklearn.feature_selection.f_classif.html). For random-32, sample 32 different channels per run using seeds 0–4. Reuse each fitted transform or index set unchanged on both views.
>
> **Readout.** After each reduction, standardize using training statistics and fit a new L2 logistic regression with C = 1. Check convergence. Report top-1 accuracy for each view and clean minus blurred accuracy in percentage points. Average the random runs and retain their range. Among the reductions, only the ranking uses labels. PCA mixes coordinates while ranking keeps them intact. Equal output size controls only one part of the comparison.
>
> **Uncertainty.** For each blurred image subtract the ranked classifier’s correct/incorrect indicator from PCA’s. Resample image IDs within class with replacement 2,000 times, preserving pairs. Multiply each mean by 100. Report the 2.5th and 97.5th percentiles. An interval spanning zero leaves the ordering unresolved. This interval covers test-image sampling for these fitted models. The five random seeds all use the same test images.
>
> **Scope.** This measures what a linear classifier can read from frozen features. A causal claim needs interventions. Keep the [DINOv3 Table 14](https://arxiv.org/abs/2508.10104) segmentation and depth reproduction separate.

> [!note]- Results to fill in during weeks 7–10
>
> Use a copy for validation and another for the final test. Record accuracy as a percentage and the drop in percentage points.
>
> | Features | Clean | Blurred | Drop |
> | --- | ---: | ---: | ---: |
> | Full 384 | — | — | — |
> | PCA 32 | — | — | — |
> | Ranked 32 | — | — | — |
> | Random 32, mean (range) | — | — | — |
>
> **One-sentence finding** · On 500 paired test images, the blurred accuracy gap (PCA minus ranked) was `gap` points, with a 95% interval from `lower` to `upper`.
>
> **Interpretation** · If the interval includes zero, report the range of plausible differences. If one method leads on both views, compare the drops before attributing its lead to blur robustness.

## Six paper cards

Use the [[curriculum/Learning Theory#Paper-reading method|paper-reading method]]. On the first Friday, save one claim and one figure. On the next, record a control to borrow and a limit on the comparison.

| Weeks | Read selectively | Question for the notebook |
| --- | --- | --- |
| 1–2 | [Functional Spines](https://arxiv.org/abs/2611.31817) · 2026 preprint | How does sensitivity to a task differ from large variance? Sketch a two-class counterexample. |
| 3–4 | [An Image Is Worth 16×16 Words](https://arxiv.org/abs/2010.11929) · model diagram | Where does the class token first interact with patches? Draw the tensor shapes. |
| 5–6 | [DINOv2](https://arxiv.org/abs/2304.07193) · frozen evaluation | Which weights change when a linear classifier is trained? List the differences from this small setup. |
| 7–8 | [Rare but Sufficient](https://arxiv.org/abs/2612.14001) · 2026 preprint | Why refit the decoder after selection? Contrast its segmentation search with my simple channel ranking. |
| 9–10 | [Benchmarking Neural Network Robustness](https://arxiv.org/abs/1903.12261) · corruptions | Which conclusions would require multiple severities or more than one corruption? |
| 11–12 | [Seeing Through Circuits](https://arxiv.org/abs/2604.14477) · Vi-CD | What would I need to intervene on before claiming a feature influences a decision? |

## Pick a thesis direction

**Recommended direction · A.** The pilot already supplies its baseline. B is a closer fit for mechanistic interpretability if repeated model runs are feasible. Confirm scope and novelty with a supervisor.

| Direction | Question and next experiment | Pick it if… |
| --- | --- | --- |
| **A · Sparse visual features** | Can [sparse PCA](https://web.stanford.edu/~hastie/Papers/spc_jcgs.pdf) preserve accuracy under blur? Compare sparse and dense projections at blocks 6 and 12. Count nonzero weights and check stability over training splits. | I want to study PCA and layer-wise features. Sparse PCA adds a new question about how many channels contribute to each component. |
| **B · Stable ViT circuits** | Do the same attention heads affect class scores after blur? Select heads on validation data. Replace outputs with training means. Compare logit changes against equally many random heads on fresh images. [Ablation controls](https://arxiv.org/abs/2604.14433) | I want to test which components affect a prediction. |
| **C · Missing visual information** | Does [CLIP](https://arxiv.org/abs/2103.00020) retrieval suffer more from a block mask or scattered missing patches? Match mask area and gallery, measure paired Recall@1 and explore failures with [SpLiCE](https://arxiv.org/abs/2402.10376). | I want to connect multimodal learning with missing data and have captioned images. |

**Working title** · Which visual features survive blur? Comparing principal components and selected channels in a frozen Vision Transformer.

**Ask a supervisor** · “Would comparing sparse and dense projections across training splits be enough for the research module, and what independent dataset or intervention would make it a thesis?”

---

## Resource library

The [ML self-study guide](https://mathpolarbear.github.io/ml-self-study/?v=a51616f) recommends theory, practical evaluation and neural networks [in that order](https://github.com/mathpolarbear/ml-self-study/tree/a51616f). Month 1 takes one lesson from each stage. The remaining weeks apply them to vision.

**Reference only** · Open one topic as needed. Original checklists and notes are in [[curriculum/Resources|Resources]], [[curriculum/bookmarks|Bookmarks]], [[curriculum/Learning Theory|Learning Theory]] and [[curriculum/Curriculum|Curriculum]].

[[#Foundations and vision|Maths and vision]] · [[#Language, agents and robotics|Language and robotics]] · [[#Computer science and engineering|CS and systems]] · [[#Research and professional practice|Research and careers]]

### Foundations and vision

> [!example]- 01 · PCA, linear algebra and visual intuition
>
> For a gap in weeks 1–2, watch one projection example, then derive the centered matrix in the notebook.
>
> **Start here** · [[blogs/Understading PCA|My PCA derivation]] · [FAU mathematical data science](https://fau-ammn.github.io/MathDataScience/) · [FAU code and notes](https://github.com/FAU-AMMN/MathDataScience) · [MML PDF](https://mml-book.github.io/book/mml-book.pdf)
>
> **Videos** · [FAU linear PCA](https://www.fau.tv/series/mathematical-data-science-1-s20/7-linear-principal-component-analysis-s20) · [FAU kernel PCA](https://www.fau.tv/series/mathematical-data-science-1-s20/8-kernel-principal-component-analysis-s20) · [Deisenroth on projections](https://www.youtube.com/playlist?list=PL93aLKqThq4jsjMq4hDxjpbUYidd0ZHUa) · [Deisenroth on PCA](https://www.youtube.com/playlist?list=PL93aLKqThq4i55ormO1UBuoT5SP2dKeb9)
>
> **Books** · [Deisenroth, Faisal & Ong · Mathematics for Machine Learning](https://mml-book.github.io/) · [Strang · Introduction to Linear Algebra, 5e](https://math.mit.edu/~gs/linearalgebra/ila5/index.html) · [Axler · Linear Algebra Done Right](https://linear.axler.net/LADR4e.pdf) · Cohen · Practical Linear Algebra for Data Science · Lang · Algebra
>
> **Courses** · [MIT 18.06 Linear Algebra — Spring 2005](https://www.mit.edu/~18.06/index.shtml) · [MIT 18.06 · 2010](https://ocw.mit.edu/courses/18-06-linear-algebra-spring-2010/) · [MIT 18.065 · Matrix Methods for ML](https://ocw.mit.edu/courses/18-065-matrix-methods-in-data-analysis-signal-processing-and-machine-learning-spring-2018/) · [Stanford EE263: Matrix Methods](http://ee263.stanford.edu/) · [EE263 slides](https://ee263.stanford.edu/archive/)
>
> **Videos** · [3Blue1Brown · Essence of Linear Algebra](https://www.youtube.com/playlist?list=PLZHQObOWTQDPD3MizzM2xVFitgF8hE_ab) · [Strang · 18.06](https://www.youtube.com/playlist?list=PLE7DDD91010BC51F8) · [Strang · 18.065](https://www.youtube.com/playlist?list=PLUl4u3cNGP63oMNUHXqIUcrkS2PivhN3k) · [Vectors and the space they live in](https://www.3blue1brown.com/lessons/vectors/)
>
> **Matrix notes** · [Cornell: determinants and row operations](https://pi.math.cornell.edu/~jerison/math2940/det-row-operations.pdf) · [Cornell: real eigenvalues](https://pi.math.cornell.edu/~jerison/math2940/real-eigenvalues.pdf) · [Cornell: invertible matrices](https://pi.math.cornell.edu/~jerison/math2940/invertible-matrices.pdf) · [NASA introduction to tensors](https://www.grc.nasa.gov/www/k-12/Numbers/Math/documents/Tensors_TM2002211716.pdf)
>
> **More notes** · [Mathematics for Machine Learning notes — Marc Peter Deisenroth](https://www.statslab.cam.ac.uk/~rds37/teaching/machine_learning/notes_cur.pdf) · [Mathematics for Machine Learning — Fleuret notes](https://fleuret.org/public/math.pdf) · [Stanford CS 205A numerical methods notes](https://graphics.stanford.edu/courses/cs205a-13-fall/assets/notes/cs205a_notes.pdf) · [Stanford CS 205L lectures](https://web.stanford.edu/class/cs205l/lectures.html)
>
> **Kernel methods** · [Gretton · kernels](https://www.youtube.com/watch?v=alrKls6BORc) · [Kernel divergence gradient flows](https://www.carmin.tv/en/video/gradient-flows-on-kernel-divergence-measures) · [Kernel PCA](https://alex.smola.org/papers/1998/SchSmoMul98.pdf) · [Robust PCA](https://arxiv.org/abs/0912.3599)
>
> **PCA reading** · [Pearson, 1901](https://doi.org/10.1080/14786440109462720) · [Hotelling, 1933](https://doi.org/10.1037/h0071325) · [Maćkiewicz & Ratajczak, 1993](https://doi.org/10.1016/0098-3004%2893%2990090-R) · [Elements of Dimensionality Reduction and Manifold Learning](https://link.springer.com/book/10.1007/978-3-031-10602-6) · [Imperial linear algebra course](https://www.coursera.org/learn/linear-algebra-machine-learning/)
>
> **Geometry papers** · [Ellipsoid fitting predictions](https://arxiv.org/abs/2310.01169) · [Approximate fitting threshold](https://arxiv.org/abs/2310.05787) · [Matrix sensing limits](https://arxiv.org/abs/2503.14121) · [Hadwiger’s covering conjecture](https://arxiv.org/abs/2611.32334)
>
> **Other seminar ideas** · Incremental and probabilistic PCA · Nonnegative matrix factorization · Matrix completion · Sparse recovery and compressed sensing

> [!example]- 02 · Calculus, probability, statistics and optimization
>
> For week 10, review paired observations and sampling variation before interpreting an interval.
>
> **Calculus courses** · [MIT 18.01: Single Variable Calculus](https://ocw.mit.edu/courses/18-01sc-single-variable-calculus-fall-2010/) · [MIT 18.02: Multivariable Calculus](https://ocw.mit.edu/courses/18-02sc-multivariable-calculus-fall-2010/) · [Mathematics for Machine Learning — Math Academy](https://mathacademy.com/courses/mathematics-for-machine-learning)
>
> **YouTube** · [3Blue1Brown · Essence of Calculus](https://www.youtube.com/playlist?list=PLZHQObOWTQDMsr9K-rj53DwVRMYO3t5Yr) · [MIT 18.02](https://www.youtube.com/playlist?list=PL4C4C8A7D06566F38) · [Stanford CS109](https://www.youtube.com/playlist?list=PLoROMvodv4rOpr_A7B9SriE_iZmkanvUg) · [StatQuest with Josh Starmer](https://www.youtube.com/channel/UCtYLUTtgS3k1Fg4y5tAhLbw)
>
> **Books** · [Nield · Essential Math for Data Science](https://www.oreilly.com/library/view/essential-math-for/9781098102920/) · [Nelson · Essential Math for AI](https://www.oreilly.com/library/view/essential-math-for/9781098107628/) · Kreyszig · Advanced Engineering Mathematics · Ross · A First Course in Probability · [Piech · Probability for Computer Scientists](https://chrispiech.github.io/probabilityForComputerScientists/en/)
>
> **Probability courses** · [Stanford CS109: Probability for Computer Scientists](http://cs109.stanford.edu/) · [CS109 schedule](https://web.stanford.edu/class/cs109/schedule.html) · [Harvard Stat 110](https://stat110.hsites.harvard.edu/) · [Berkeley EECS 126: Probability and Random Processes](https://www2.eecs.berkeley.edu/Courses/EECS126/) · [ProbabilityCourse.com](https://www.probabilitycourse.com/) · [MIT Fundamentals of Probability lecture notes](https://ocw.mit.edu/courses/6-436j-fundamentals-of-probability-fall-2018/pages/lecture-notes/)
>
> **Statistics courses** · [CMU 36-705: Intermediate Statistics (Theoretical)](http://stat.cmu.edu/~siva/teaching/705) · [MIT 18.650: Statistics for Applications](https://ocw.mit.edu/courses/18-650-statistics-for-applications-fall-2016/) · [Descriptive Statistics](https://www.udacity.com/course/descriptive-statistics--cd12638) · [Intro to Inferential Statistics](https://www.udacity.com/course/intro-to-inferential-statistics--ud201)
>
> **Statistics books** · Heumann, Schomaker & Shalabh · Introduction to Statistics and Data Analysis · Wasserman · All of Statistics · [Foundations of Data Science](https://www.cs.cornell.edu/jeh/book.pdf) · [Forecasting · Principles and Practice with Python](https://otexts.com/fpppy/)
>
> **Convex optimization** · [Stanford EE364A: Convex Optimization I](http://ee364a.stanford.edu/) · [Boyd’s slides](https://web.stanford.edu/class/ee364a/lectures.html) · [Boyd & Vandenberghe · textbook](https://web.stanford.edu/~boyd/cvxbook/) · [YouTube lectures](https://www.youtube.com/playlist?list=PLoROMvodv4rMJqxxviPa4AmDClvcbHi6h) · [Stanford Engineering Everywhere](https://see.stanford.edu/Course/EE364A)
>
> **Courses and notes** · [CMU 10-725: Convex Optimization](http://stat.cmu.edu/~siva/teaching/725) · [Berkeley EECS 127/227A: Optimization Models in Engineering](https://people.eecs.berkeley.edu/~elghaoui/Teaching/EECS127/) · [Convex Optimization lecture notes](https://arxiv.org/abs/2607.11664)
>
> **Further books** · Sra, Nowozin & Wright · Optimization for Machine Learning · Chvátal · Linear Programming · Vanderbei · Linear Programming, Foundations and Extensions

> [!example]- 03 · Machine learning, evaluation and learning theory
>
> The three main stops are CS229 for the derivation, Inria for evaluation and Karpathy for backpropagation. Use the other courses to look up a particular question.
>
> **Guide courses** · [Stanford CS229: Machine Learning](https://cs229.stanford.edu/) · [CS229 recordings](https://see.stanford.edu/Course/CS229) · [MIT 6.036](https://openlearninglibrary.mit.edu/courses/course-v1:MITx%2B6.036%2B1T2019/about) · [Inria · scikit-learn](https://inria.github.io/scikit-learn-mooc/) · [Karpathy · Zero to Hero](https://github.com/karpathy/nn-zero-to-hero) · [fast.ai](https://course.fast.ai/)
>
> **Validation** · [[notes/Maths/Probability/Logistic Regression|My logistic regression notes]] · [Inria · grouped splits](https://inria.github.io/scikit-learn-mooc/python_scripts/cross_validation_grouping.html) · [Sebastian Raschka's machine-learning overview notes](https://sebastianraschka.com/pdf/lecture-notes/stat479fs18/01_ml-overview_notes.pdf) · [Machine-learning teaching tricks](https://blog.shakirm.com/ml-series/trick-of-the-day/)
>
> **Intro courses** · [Google ML Crash Course](https://developers.google.com/machine-learning/crash-course/) · [Berkeley CS189](https://eecs189.org/fa26/) · [Princeton COS 324](https://princeton-cos324.github.io/) · [Princeton course notes](https://princeton-introml.github.io/files/COS324_Course_Notes.pdf) · [Andrew Ng's Machine Learning course](https://www.coursera.org/learn/machine-learning) · [UBC Lectures on Machine Learning](https://www.cs.ubc.ca/~schmidtm/Courses/LecturesOnML/)
>
> **Theory courses** · [Caltech Learning From Data lectures](https://home.work.caltech.edu/lectures.html#lectures) · [Hsu · Columbia COMS 4771](https://www.cs.columbia.edu/~djhsu/coms4771-f25/) · [Hsu · COMS 4773](https://www.cs.columbia.edu/~djhsu/coms4773-s24/) · [Statistical Learning Theory notes](https://www.cs.columbia.edu/~verma/classes/ml/ref/ref_intro_lt.pdf) · [CMU ML Core Curriculum](https://www.ml.cmu.edu/academics/ml-core.html)
>
> **Books** · [Abu-Mostafa et al. · Learning From Data](https://amlbook.com/) · [Shalev-Shwartz & Ben-David · Understanding Machine Learning](https://www.cs.huji.ac.il/~shais/UnderstandingMachineLearning/understanding-machine-learning-theory-algorithms.pdf) · [Introduction to Statistical Learning with Python](https://www.statlearning.com/) · [Géron · Hands-On Machine Learning, 3e](https://www.oreilly.com/library/view/hands-on-machine-learning/9781098125967/)
>
> **Theory books** · [Vapnik · The Nature of Statistical Learning Theory](https://statisticalsupportandresearch.wordpress.com/wp-content/uploads/2017/05/vladimir-vapnik-the-nature-of-statistical-learning-springer-2010.pdf) · [_Foundations of Machine Learning_ resources](https://cs.nyu.edu/~mohri/mlbook/) · [_Machine Learning_ — Tom Mitchell](https://www.cs.cmu.edu/~tom/files/MachineLearningTomMitchell.pdf)
>
> **Statistical learning** · Hastie, Tibshirani & Friedman · The Elements of Statistical Learning · [Bayes-optimal quadratic networks](https://arxiv.org/abs/2408.03733) · [The Nuclear Route](https://arxiv.org/abs/2505.17958) · [Gradient flow in quadratic networks](https://arxiv.org/abs/2601.10483) · [Scaling laws and spectra](https://arxiv.org/abs/2509.24882)
>
> **Indexes** · [Stanford Engineering Everywhere](https://see.stanford.edu/) · [Foundations of AI/ML Course Atlas](https://pracha.me/foundations/ai-ml-course-atlas/) · [PaperCode](https://papercode.in/) · [[curriculum/Learning Theory#Algorithmic Game Theory — Just-in-Time Math Toolkit|Game theory and mechanism design]]

> [!example]- 04 · Deep learning and neural network implementation
>
> When a gradient is confusing, trace the tensor shapes and compare a manual derivative with autograd.
>
> **Tutorials and video** · [Karpathy · micrograd](https://www.youtube.com/watch?v=VMj-3S1tku0) · [3Blue1Brown · Neural Networks](https://www.youtube.com/playlist?list=PLZHQObOWTQDNU6R1_67000Dx_ZCJB-3pi) · [PyTorch fundamentals](https://docs.pytorch.org/tutorials/beginner/basics/intro.html) · [Chain rule, Jacobians, autograd, and tensor shapes](https://heiner.ai/blog/2023/02/19/chain-rule-jacobians-autograd-shapes.html)
>
> **Training** · [Stanford CS312 · Deep Learning Alchemy](https://bulletin.stanford.edu/courses/cs-312) · [Loss landscapes](https://arxiv.org/abs/1712.09913) · [Plotting code](https://github.com/tomgoldstein/loss-landscape) · [Scikit-learn, PyTorch and Hugging Face](https://www.coursera.org/professional-certificates/machine-learning-scikit-learn-pytorch-hugging-face) · [PyTorch for Deep Learning](https://www.coursera.org/professional-certificates/pytorch-for-deep-learning)
>
> **Books** · [Goodfellow, Bengio & Courville · Deep Learning](https://www.deeplearningbook.org/) · [Dive into Deep Learning](https://en.d2l.ai/) · [Nielsen · Neural Networks and Deep Learning](http://neuralnetworksanddeeplearning.com/) · Rojas · Neural Networks, A Systematic Introduction
>
> **Courses** · [MIT 6.S191](https://introtodeeplearning.com/) · [NYU Deep Learning](https://atcold.github.io/NYU-DLFL25U/) · [NYU DS-GA 1008 · LeCun and collaborators, 2021](https://atcold.github.io/NYU-DLSP21/)
>
> **Papers** · [The Principles of Deep Learning Theory](https://arxiv.org/abs/2106.10165) · [Mathematical Foundations of Deep Learning](https://arxiv.org/abs/2603.18387) · [Recurrent Neural Network Regularization](https://arxiv.org/abs/1409.2329) · [Representation Learning: A Review and New Perspectives](https://arxiv.org/abs/1206.5538)

> [!example]- 05 · Computer vision, CLIP and video
>
> Revisit the video project after the pilot. On the same point tracks, compare image and video features under motion, blur and occlusion. Separate frozen evaluation from any test-time adaptation.
>
> **Vision courses** · [EPFL CS-503: Visual Intelligence](https://edu.epfl.ch/coursebook/en/visual-intelligence-CS-503) · [Michigan EECS 498/598 · Deep Learning for Computer Vision](https://web.eecs.umich.edu/~justincj/teaching/eecs498/WI2022/syllabus.html) · [Stanford CS231n](https://cs231n.stanford.edu/) · [HPI Computer Vision](https://open.hpi.de/learn/computervision2025) · [3D Geometric Vision](https://github.com/anaumghori/3D-geometric-vision)
>
> **Graphics and perception** · [UT Austin CS376](https://vision.cs.utexas.edu/376-spring2018/#Syllabus) · [Stanford CS148](https://web.stanford.edu/class/cs148/index.html) · [Ringach on receptive fields](https://pubmed.ncbi.nlm.nih.gov/12091567/) · [Convolutional deep belief networks](https://www.robotics.stanford.edu/~ang/papers/icml09-ConvolutionalDeepBeliefNetworks.pdf)
>
> **EPFL CS-503** · [CS-503 lecture index](https://graphsearch.epfl.ch/en/course/CS-503) · [image formation and transformation](https://graphsearch.epfl.ch/en/lecture/0_s3kl2hy6) · [neuroscience and visual intelligence](https://graphsearch.epfl.ch/lecture/0_88lpdzy9) · [Homework repository](https://github.com/EPFL-VILAB/2026-Spring-CS503-Visual-Intelligence-Homework)
>
> **Practice in order** · [nanoGPT → nanoMaskGIT → nano4M](https://github.com/EPFL-VILAB/2026-Spring-CS503-Visual-Intelligence-Homework/blob/main/NanoFM_Homeworks/README.md) · [nanoMFM notebooks](https://github.com/EPFL-VILAB/nanoMFM) · Some lecture recordings require an EPFL login.
>
> **Books** · [MIT · Foundations of Computer Vision](https://visionbook.mit.edu/) · [Palmer · Vision Science](https://mitpress.mit.edu/9780262161831/vision-science/) · [Gibson · The Ecological Approach to Visual Perception](https://www.routledge.com/The-Ecological-Approach-to-Visual-Perception-Classic-Edition/Gibson/p/book/9781848725782)
>
> **Papers and guides** · [AlexNet](https://proceedings.neurips.cc/paper/2012/hash/c399862d3b9d6b76c8436e924a68c45b-Abstract.html) · [ResNet](https://arxiv.org/abs/1512.03385) · [CLIP paper](https://arxiv.org/abs/2103.00020) · [Contrastive representation learning](https://lilianweng.github.io/posts/2021-05-31-contrastive/) · [DINOv3](https://arxiv.org/abs/2508.10104) · [DINOv3 code and weight access](https://github.com/facebookresearch/dinov3)
>
> **CLIP labs** · [[notes/papers/CLIP|My CLIP notes]] · [CLIP zero-shot classification notebook](https://github.com/andandandand/practical-computer-vision/blob/main/notebooks/CLIP_Intro_Zero_Shot_Classification_and_Embeddings.ipynb) · [CLIP experiments notebook](https://colab.research.google.com/github/andandandand/practical-computer-vision/blob/main/notebooks/Cats_and_CLIP_Simple_Experiments.ipynb) · [Dataset curation with CLIP and LeNet](https://colab.research.google.com/github/andandandand/practical-computer-vision/blob/main/notebooks/Image_Dataset_Curation_with_Foundation_and_Specialist_Models_MNIST_CLIP_vs_LeNet5.ipynb)
>
> **Inspection** · [TensorFlow Embedding Projector](https://projector.tensorflow.org/) · [FiftyOne nuScenes explorer](https://try.fiftyone.ai/datasets/nuscenes/samples?groupId=6509e96c12efff682ef7b286) · [Unsplash Lite 5K dataset](https://www.kaggle.com/datasets/matthewjansen/unsplash-lite-5k) · [YoloGemma](https://github.com/adithya-s-k/YoloGemma)
>
> **Video papers** · [TAP-Vid · tracking benchmark](https://arxiv.org/abs/2211.03726) · [FRAME · video features](https://arxiv.org/abs/2506.05543) · [DINO-Tracker · test-time adaptation](https://arxiv.org/abs/2403.14548) · [VideoFlexTok](https://videoflextok.epfl.ch/)
>
> **Other projects** · YOLOv1 and R-CNN feature extraction · Inpainting under random and block masks · Mini-CLIP trained from scratch
>
> **Reproduction resources** · [NeurIPS ML Intern](https://huggingface.co/Neurips-2026-MLIntern-Repro) · [DINOv3 first submission](https://arxiv.org/abs/2508.10104v1) · Compare the DINOv2 and DINOv3 segmentation and depth evaluations only with matching heads and data.

> [!example]- 06 · Interpretability, representation learning and alignment
>
> Choose an intervention, a matched control and an output score before inspecting an attention map.
>
> **Courses** · [Mechanistic Interpretability](https://mechinterp.com/) · [AI Alignment course](https://alignment-w2024.notion.site/) · [Stanford CS330: Deep Multi-Task and Meta Learning](https://cs330.stanford.edu/) · [14021 · Explainable Machine Learning](https://www.b-tu.de/modul/14021)
>
> **Circuit papers** · [A Mathematical Framework for Transformer Circuits](https://transformer-circuits.pub/2021/framework/index.html) · [Transformers Learn Shortcuts to Automata](https://arxiv.org/abs/2210.10749) · [Transformer Grammars](https://arxiv.org/abs/2203.00633) · [Interpreting Othello-GPT](https://www.lesswrong.com/s/nhGNHyJHbrofpPbRG) · [Length generalization](https://arxiv.org/abs/2310.16028)
>
> **Features and training** · [Progress measures for grokking](https://arxiv.org/abs/2301.05217) · [A Toy Model of Universality](https://arxiv.org/abs/2302.03025) · [Toy Models of Superposition: double descent](https://transformer-circuits.pub/2023/toy-double-descent/index.html) · [Discovering Latent Knowledge Without Supervision](https://arxiv.org/abs/2212.03827)
>
> **Analysis** · [Interpreting Neural Networks through the Polytope Lens](https://arxiv.org/abs/2211.12312) · [Finding Neurons in a Haystack](https://arxiv.org/abs/2305.01610) · [AttentionViz](https://arxiv.org/abs/2305.03210) · [Steering GPT-2 XL](https://www.lesswrong.com/posts/5spBue2z2tw4JuDCx/steering-gpt-2-xl-by-adding-an-activation-vector) · [Q-Probe](https://github.com/likenneth/q_probe) · [Layer-wise relevance propagation tutorial](https://git.tu-berlin.de/gmontavon/lrp-tutorial)
>
> **Model editing** · [Locating and Editing Factual Associations in GPT](https://arxiv.org/abs/2202.05262) · [ROME implementation](https://github.com/kmeng01/rome)
>
> **Related reading** · [Situational Awareness](https://situational-awareness.ai/) · [Privacy risks of online identification](https://arxiv.org/abs/2602.16800)
>
> **Methods to compare** · Feature importance · LIME and SHAP · Counterfactual examples · Clustering · Self-supervised learning
>
> **Module leads** · MIT and Toronto on few-shot learning · MIT, Stanford and CMU on catastrophic forgetting and non-stationary data

> [!example]- 07 · Probabilistic ML, causality and graphs
>
> Use these when the question concerns uncertainty, dependencies or the effect of an intervention.
>
> **Courses** · [Blei · Foundations of Graphical Models](https://www.cs.columbia.edu/~blei/fogm/2025F/readings.html) · [Cambridge · Probabilistic Machine Learning](https://www.cl.cam.ac.uk/teaching/2021/LE49/materials.html) · [Stanford CS228](https://cs.stanford.edu/~ermon/cs228/index.html) · [MIT 6.438](https://ocw.mit.edu/courses/6-438-algorithms-for-inference-fall-2014/download/) · [Harvard CS281](https://groups.seas.harvard.edu/courses/cs281/)
>
> **Books** · [Murphy · Probabilistic Machine Learning, both volumes](https://www.cs.ubc.ca/~murphyk/) · [PML introduction](https://probml.github.io/pml-book/book1.html) · [Bishop · Pattern Recognition and Machine Learning](https://www.microsoft.com/en-us/research/people/cmbishop/prml-book/)
>
> **Causal inference** · [Stanford GSB · ML and Causal Inference](https://www.gsb.stanford.edu/faculty-research/labs-initiatives/sil/research/methods/ai-machine-learning/short-course) · [80-516: Causality and Machine Learning](https://www.andrew.cmu.edu/course/80-516/)
>
> **Graph learning** · [Stanford CS224W: Machine Learning with Graphs](https://web.stanford.edu/class/cs224w/) · MIT and Berkeley GNN modules on graph convolutions and message passing

### Language, agents and robotics

> [!example]- 08 · NLP, Transformers and the four-book sequence
>
> Read the four books from left to right. Move to distributed training once the model fits and trains on one device.
>
> **Books in order** · [Natural Language Processing with Transformers](https://nlp-with-transformers.github.io/website/) · [Hands-On Generative AI with Transformers and Diffusion Models](https://www.oreilly.com/library/view/hands-on-generative-ai/9781098149239/) · [Vision Language Models](https://www.oreilly.com/library/view/vision-language-models/9798341624030/) · [The Ultra-Scale Playbook](https://huggingface.co/spaces/nanotron/ultrascale-playbook)
>
> **CMU to Stanford** · [10-202 · Modern AI](https://modernaicourse.org/) · [11-667 · LLMs](https://2025.cmu-llms.org/schedule/) · [LLM assignments](https://2025.cmu-llms.org/assignments/) · [11-711 · Advanced NLP](https://cmu-anlp.org/schedule/) · [NLP assignments](https://cmu-anlp.org/assignments/) · [CS329H · Human Preferences](https://web.stanford.edu/class/cs329h/)
>
> **Courses** · [Stanford CS224n](https://web.stanford.edu/class/archive/cs/cs224n/cs224n.1246/index.html) · [Hugging Face LLM Course](https://huggingface.co/learn/llm-course/chapter1/1) · [Stanford CS336](https://cs336.stanford.edu/) · [Stanford CS 324: Large Language Models](https://stanford-cs324.github.io/winter2022/lectures/introduction/) · [Rush NLP](https://rush-nlp.com/)
>
> **Explanations** · [[notes/papers/attention-is-all-you-need|My attention notes]] · [Understanding Transformers and Attention Mechanisms](https://arxiv.org/abs/2604.00965) · [Transformer math](https://pranavcm.com/blogs/transformermath.html) · [Understanding transformers beyond the math](https://kalomaze.bearblog.dev/understanding-transformers-beyond-the-math/) · [Interactive transformer explanation](https://www.k-a.in/transformer.html)
>
> **Books and visuals** · [Foundations of Large Language Models](https://arxiv.org/abs/2501.09223) · [Embedding visualization](https://dch.xyz/projects/embedding-viz/) · [Alisa's Book of LLMs](https://alisawuffles.notion.site/alisa-s-book-of-llms)
>
> **Build** · [Build and Train an LLM with JAX](https://www.deeplearning.ai/short-courses/build-and-train-an-llm-with-jax/) · [How to Train Your GPT](https://github.com/raiyanyahya/how-to-train-your-gpt) · [OLMo Core](https://github.com/allenai/olmo-core) · [GPT-2 implementation — Laz4rz](https://github.com/Laz4rz/GPT-2) · [GPT-2 implementation — AnirudhhRamesh](https://github.com/AnirudhhRamesh/GPT2)
>
> **Tokens and caching** · [[notes/LLMs/Tokenization/BPE|My BPE notes]] · [Implementing byte-pair encoding](https://website-v4-jet-one.vercel.app/blog/implementing-bpe) · [Another BPE walkthrough](https://ash-01xor.github.io/blog/posts/BPE/) · [KV caching and attention](https://goyalayus.github.io/blog/kv-caching-attention.html) · [SnapKV interactive walkthrough](https://molab.marimo.io/github/utk7arsh/SnapKV-Marimo/blob/master/notebooks/walkthrough.py/wasm)

> [!example]- 09 · Language and translation papers
>
> Use the Toronto list to trace how language models move from counting to learned representations.
>
> **Course and videos** · [Toronto CSC401](https://www.cs.toronto.edu/~kenshi/csc401/) · [2024 YouTube lectures](https://www.youtube.com/playlist?list=PLEXdjTIXzha3eS4Mnphir5PyKPehcZm0H)
>
> **Smoothing and inference** · [Good-Turing vs deleted estimation](https://www.sciencedirect.com/science/article/abs/pii/088523089190016J) · [Smoothing techniques](https://aclanthology.org/P96-1041/) · [Rabiner · Hidden Markov models](https://web.mit.edu/6.435/www/Rabiner89.pdf)
>
> **Classic NLP** · [Sentence alignment](https://aclanthology.org/P91-1023/) · [Transformation-based tagging](https://aclanthology.org/J95-4004/) · [Sentence boundaries](https://aclanthology.org/C12-2096/) · [Reinterpreting the Lighthill report](https://discovery.ucl.ac.uk/id/eprint/10105726/)
>
> **Neural translation** · [Sequence to sequence](https://arxiv.org/abs/1409.3215) · [Bahdanau et al. · Learning to align and translate](https://arxiv.org/abs/1409.0473) · [Luong et al. · Attention](https://aclanthology.org/D15-1166/) · [Exploring translation architectures](https://aclanthology.org/D17-1151/) · [Attention Is All You Need](https://arxiv.org/abs/1706.03762)

> [!example]- 10 · Multimodal learning, generation and energy-based models
>
> For thesis C, first reproduce a small image–text retrieval example. Leave generative modeling for a separate experiment.
>
> **Multimodal courses** · [CMU 11-777: Multimodal Machine Learning](https://cmu-mmml.github.io/) · [CMU 16-892: Multimodal Foundation Models Seminar](https://cs.cmu.edu/~deva/teach/16-892) · [Berkeley CS294-43: Large Scale Vision and Language Models](https://cs294-43-fall2024.pages.dev/) · [Rice COMP 646: Deep Learning for Vision and Language](https://www.cs.rice.edu/~vo9/deep-vislang/)
>
> **Models and papers** · [Fuyu-8B](https://www.adept.ai/blog/fuyu-8b/) · [SenseNova NEO-unify](https://huggingface.co/blog/sensenova/neo-unify) · [DeepSeek-OCR](https://huggingface.co/deepseek-ai/DeepSeek-OCR) · [Token pruning for vision-language models](https://www.overshoot.ai/blogs/an-introduction-to-token-pruning-for-vlms)
>
> **Generation** · [MIT 6.S087: Foundation Models and Generative AI](https://ocw.mit.edu/courses/6-s087-foundation-models-and-generative-ai-january-iap-2024/) · Stanford and Berkeley diffusion theory seminars · [Diffusion Models from Scratch](https://www.peterholderrieth.com/blog/2023/Diffusion-Models-From-Scratch-1d-Manifold/) · [MIT diffusion lecture notes](https://diffusion.csail.mit.edu/2026/docs/lecture_notes.pdf) · [VQGAN-CLIP](https://arxiv.org/abs/2204.08583)
>
> **Energy and score matching** · [Energy-Based Models — Stanford CS236 Lecture 11](https://cs236.stanford.edu/assets/slides/cs236_lecture11.pdf) · [A Tutorial on Energy-Based Learning](https://cs.nyu.edu/~yann/research/ebm/index.html)
>
> **Experiments** · [Learning Invariances](https://github.com/g-benton/learning-invariances) · [Shap-Editor](https://github.com/silent-chen/Shap-Editor)

> [!example]- 11 · Retrieval, topic modeling, document tutors and agents
>
> Revisit the document tutor by comparing keyword retrieval with embeddings on the same questions. Inspect retrieval errors before changing the answer generator.
>
> **Start here** · [[notes/Information Retrieval/Information retrieval|My IR notes]] · [[notes/Workshops/Nvidia nemotron Workshop|Nemotron workshop]] · [Manning, Raghavan & Schütze · Introduction to Information Retrieval](https://nlp.stanford.edu/IR-book/) · [Text and code embeddings](https://arxiv.org/abs/2201.10005)
>
> **Topic models** · [Understanding UMAP](https://pair-code.github.io/understanding-umap/) · [BERTopic](https://maartengr.github.io/BERTopic/index.html) · [Embedding Wikipedia archives](https://cohere.com/blog/embedding-archives-wikipedia) · [NVIDIA topic-modeling blueprint](https://build.nvidia.com/station/topic-modeling)
>
> **Cookbooks and evaluation** · [Cohere RAG cookbooks](https://docs.cohere.com/page/cookbooks#rag) · [OpenAI Cookbook](https://developers.openai.com/cookbook/) · [Haystack hallucination score calculator](https://haystack.deepset.ai/cookbook/hallucination_score_calculator) · [BacKGProp](https://github.com/nitkannen/BacKGProp-AAAI-22)
>
> **Agents** · [Berkeley CS294-258: Language Agents in Interaction](https://www.alanesuhr.com/294_sp24.html) · [Harvard CS2680 · Modern AI Systems](https://cs2680.seas.harvard.edu/) · [MicroThink](https://github.com/carlosguealv/microthink) · [Generative Agents](https://arxiv.org/abs/2304.03442) · [ActGPT](https://github.com/ethanhe42/ActGPT)
>
> **Engineering** · [Composer 2 technical report](https://cursor.com/resources/Composer2.pdf) · [GEPA: Reflective Prompt Evolution](https://arxiv.org/abs/2507.19457) · Michigan EECS 498-016 · Applied Agentic Software Engineering
>
> **Agent evaluation** · [Stanford CS329Z](https://cs329z.stanford.edu/) · [Evals for AI Engineers](https://www.oreilly.com/library/view/evals-for-ai/9798341660717/) · [Preface](https://oreilly.com/library/view/evals-for-ai/9798341660717/preface01.html)
>
> **Search and discovery papers** · [AlphaEvolve](https://arxiv.org/abs/2506.13131) · [PACEvolve](https://arxiv.org/abs/2601.10657) · [DeltaEvolve](https://arxiv.org/abs/2602.02919) · [Structured scaling](https://arxiv.org/abs/2604.19341) · [MLEvolve](https://arxiv.org/abs/2606.06473) · [EvoX](https://arxiv.org/abs/2602.23413) · [Dream-RSI](https://arxiv.org/abs/2609.14858)

> [!example]- 12 · Reinforcement learning, deep RL and human feedback
>
> Start with the value of a state and a policy. Move to deep RL and reward modeling after explaining a simple tabular example.
>
> **Courses** · [Stanford CS234: Reinforcement Learning](https://web.stanford.edu/class/cs234/) · [Berkeley CS285: Deep Reinforcement Learning](https://rail.eecs.berkeley.edu/deeprlcourse/) · [Georgia Tech CS 7642](https://omscs.gatech.edu/cs-7642-reinforcement-learning) · [TU Darmstadt · Foundations to Deep Approaches](https://www.ias.informatik.tu-darmstadt.de/Teaching/ReinforcementLearning)
>
> **Book and lectures** · [Sutton & Barto · Reinforcement Learning, An Introduction](https://incompleteideas.net/book/the-book-2nd.html) · [David Silver · UCL](https://www.davidsilver.uk/teaching/) · [CS285 on YouTube](https://www.youtube.com/playlist?list=PL_iWQOsE6TfVYGEGiAOMaOzzv41Jfm_Ps) · [Deep Reinforcement Learning notes](https://jasonppy.github.io/deeprl/deeprl-1-Intro/)
>
> **Practice** · [Alberta · RL Specialization](https://www.coursera.org/specializations/reinforcement-learning) · [Hugging Face Deep RL Course](https://huggingface.co/learn/deep-rl-course/unit0/introduction) · [OpenAI Spinning Up](https://spinningup.openai.com/en/latest/) · [Hands-on Modern RL](https://github.com/walkinglabs/hands-on-modern-rl) · [CS 5180 Reinforcement Learning](https://github.com/keivalya/cs5180-rl)
>
> **Experiments** · [Playing FPS Games with Deep Reinforcement Learning](https://arxiv.org/abs/1609.05521) · [OpenAI Evolution Strategies](https://openai.com/index/evolution-strategies/) · [Making RL fast](https://finbarr.ca/making-rl-fast/) · [MaxRL](https://zanette-labs.github.io/MaxRL/) · [Dota RL bot](https://timzaman.com/rl-dota-bot)
>
> **RLHF** · [Lambert · The RLHF Book](https://rlhfbook.com/) · [Hugging Face RLHF resources](https://huggingface.co/blog/rlhf) · [CS329H recordings](https://www.youtube.com/playlist?list=PLoROMvodv4rNm525zyAObP4al43WAifZz) · [RL for language model training](https://polina-tsvilodub.github.io/RL4-language-model-training/intro.html) · [PPO lecture](https://polina-tsvilodub.github.io/RL4-language-model-training/RLHF_PPO.html)
>
> **Course materials** · [Georgia Tech OMSCS](https://omscs.gatech.edu/) · [CS329H Fall 2025](https://web.stanford.edu/class/cs329h/fall2025/) · [Policy gradients and reward models](https://polina-tsvilodub.github.io/RL4-language-model-training/04a-PG-RMs.pdf)

> [!example]- 13 · Robotics, embodied intelligence and world models
>
> Connect state estimation to planning first. Then use CS285 for model-based RL and Berkeley language agents for grounded reasoning.
>
> **Books** · [Barfoot · State Estimation for Robotics](https://asrl.utias.utoronto.ca/~tdb/bib/barfoot_ser24.pdf) · [LaValle · Planning Algorithms](https://lavalle.pl/planning/) · [Feedback Systems](https://fbswiki.org/) · [Algorithms for Decision Making](https://algorithmsbook.com/)
>
> **Courses and tutorials** · [Robot Learning: A Tutorial](https://arxiv.org/abs/2510.12403) · [ETH Robot Learning](https://cvg.ethz.ch/lectures/Robot-Learning/) · [Princeton Introduction to Robotics](https://irom-lab.princeton.edu/intro-to-robotics/) · [Foundations of Robotics](https://github.com/yun-long/Foundations-of-Robotics) · CMU robotics and embodied AI
>
> **Stanford** · [CS123 · Building AI-Enabled Robots](https://cs123-stanford.readthedocs.io/en/latest/index.html) · [CS221 · Artificial Intelligence](https://stanford-cs221.github.io/autumn2026/) · [CS221 lectures](https://youtube.com/playlist?list=PLoROMvodv4rMeDqwS1yFl3j3sR_-MQNEN)
>
> **YouTube and exercises** · [Udacity CS373 · AI for Robotics](https://www.youtube.com/playlist?list=PLAwxTw4SYaPkCSYXw6-a_aAoXVKLDwnHK) · [Georgia Tech notes](https://courses.learntosolveit.com/gatech/cs8803-o01/) · [CS373 exercises](https://github.com/jeremy-shannon/udacity-AI-for-robotics)
>
> **Build** · [LeRobot tutorial](https://huggingface.co/spaces/lerobot/robot-learning-tutorial) · [Building Intelligent Autonomous Navigation Agents](https://arxiv.org/abs/2106.13415) · [Vision-language-action build notes](https://keivalya.substack.com/p/building-vision-language-action-from)

> [!example]- 14 · Computational neuroscience and AI for science
>
> Use these for perception, biological inspiration and scientific applications.
>
> **Neuroscience** · [[notes/BCI/BCI|My BCI notes]] · [Computation and the Brain](https://computationandbrain.github.io/about/) · [Neuromatch Computational Neuroscience](https://compneuro.neuromatch.io/tutorials/intro.html) · [Computational Neuroscience prerequisites](https://compneuro.neuromatch.io/prereqs/ComputationalNeuroscience.html) · [Neuromatch Deep Learning prerequisites](https://deeplearning.neuromatch.io/prereqs/DeepLearning.html)
>
> **Background** · [Neuroscience and artificial neural networks](https://zswitten.github.io/2019/08/04/neuroscience-neural-networks-0.html) · [Brain input/output techniques](https://notes.invertedpassion.com/Consciousness/Overview+of+brain+input-output+techniques) · [Neuroplasticity](https://biotech.ucdavis.edu/blog/neuroplasticity) · [Active inference textbooks](https://github.com/felipe-parodi/awesome-active-inference#textbooks)
>
> **Science courses** · [Princeton COS 598L: Machine Learning for Structural Biology](https://www.cs.princeton.edu/courses/archive/spr26/cos598L/) · [Harvard · Protein folding lectures](https://nazimbouatta.scholars.harvard.edu/lectures) · [Bouatta · AlphaFold2 on YouTube](https://www.youtube.com/watch?v=ri39B0Voujc) · [Brown CSCI 2951G: Computational Protein Folding](https://cs.brown.edu/courses/csci2951-g/description.pdf)
>
> **Scientific ML** · [MIT IAP: Scientific Machine Learning](https://math.mit.edu/academics/iap2020.php) · [MIT 6.S951: AI for Science — Generative AI for Scientific Discovery](https://www.eecs.mit.edu/academics/subject-updates/subject-updates-fall-2026/) · [Keras Molecules](https://github.com/maxhodak/keras-molecules) · Physics-informed neural networks · Feynman · Six Easy Pieces

### Computer science and engineering

> [!example]- 15 · Discrete maths, data structures and algorithms
>
> For Berkeley CS188, take CS70 logic, graphs and counting, then probability through expectation. Add Markov chains for decision processes. For coding, begin with Sheehy and use Erickson after learning basic data structures.
>
> **Discrete courses** · [MIT 6.042J · Mathematics for Computer Science](https://dspace.mit.edu/entities/publication/7bc3a81d-b12d-49de-9fcc-b0b2d3462760) · [Berkeley CS70 · Fall 2017](https://www.fa17.eecs70.org/) · [CS70 notes and course site](https://www.eecs70.org/) · [Berkeley CS188 · AI](https://inst.eecs.berkeley.edu/~cs188/fa26/)
>
> **Discrete books** · Fleck · Building Blocks for Theoretical Computer Science · Lehman, Leighton & Meyer · Mathematics for Computer Science
>
> **Data structures** · [Sheehy · A First Course on Data Structures in Python](https://donsheehy.github.io/datastructures/) · [Morin · Open Data Structures](https://opendatastructures.org/) · Kubica · Data Structures the Fun Way · [CSES Data Structures and Algorithms](https://cses.fi/tira26k/list/)
>
> **Algorithms** · [Erickson · Algorithms](https://jeffe.cs.illinois.edu/teaching/algorithms/) · [Illinois CS 374 A · Spring 2026 resources](https://courses.grainger.illinois.edu/cs374al1/sp2026/resources/) · [MIT 6.006: Introduction to Algorithms — Spring 2020](https://ocw.mit.edu/courses/6-006-introduction-to-algorithms-spring-2020/pages/syllabus/) · [UC Berkeley CS 170](https://cs170.org/) · [MIT 6.0002 · Computational Thinking and Data Science](https://ocw.mit.edu/courses/6-0002-introduction-to-computational-thinking-and-data-science-fall-2016/)
>
> **Practice** · [NeetCode Roadmap / NeetCode 150](https://neetcode.io/roadmap) · [Algorithms collection](https://github.com/imteekay/algorithms) · [Maths, CS, and AI Compendium](https://github.com/HenryNdubuaku/maths-cs-ai-compendium) · [Pseudocode notes](https://www.ajaymisra.com/posts/psuedocode)

> [!example]- 16 · Programming, electronics and computer systems
>
> Trace a small program from source code through memory and the processor.
>
> **Programming languages** · [CS262 course index](https://www.classcentral.com/course/udacity-programming-languages-325) · [Udacity CS262 on YouTube](https://www.youtube.com/playlist?list=PLAwxTw4SYaPlI9QCVVfXxwJYqJWyts10f) · [CS262 examples](https://github.com/xljiang/udacity-cs262-programming-languages) · Abelson & Sussman · Structure and Interpretation of Computer Programs
>
> **Course notes** · [Udacity translations](https://github.com/udacity-china-translation) · [OSTEP contents](https://pages.cs.wisc.edu/~remzi/OSTEP/toc.pdf) · [Stanford CS193T · Thinking with AI](https://web.stanford.edu/class/archive/cs/cs193t/cs193t.1272/)
>
> **Hardware books** · [Petzold · Code, 2e](https://www.charlespetzold.com/books/) · [Hughes · Practical Electronics](https://www.oreilly.com/library/view/practical-electronics-components/9781449373221/titlepage01.html) · Bryant & O’Hallaron · Computer Systems, A Programmer’s Perspective · Arpaci-Dusseau & Arpaci-Dusseau · Operating Systems, Three Easy Pieces
>
> **Video** · [MIT 6.004 Computation Structures — Fall 2018](https://www.youtube.com/playlist?list=PLDSlqjcPpoL64CJdF0Qee5oWqGS6we_Yu) · [Ben Eater · Build a 65C02 computer](https://www.youtube.com/playlist?list=PLowKtXNTBypFbtuVMUVXNR0z1mu7dp7eH) · [Core Dumped](https://www.youtube.com/@CoreDumpped) · [Spanning Tree](https://spanningtree.me/) · [Kurose · Computer Networks and the Internet](https://www.youtube.com/playlist?list=PLR0IdDTkotUZuZtT8K3pnAjyWV_e5Hh39)
>
> **Engineering books** · Hunt & Thomas · The Pragmatic Programmer · Ghezzi, Jazayeri & Mandrioli · Fundamentals of Software Engineering · ByteByteGo · System Design, The Big Archive

> [!example]- 17 · Data engineering and Python practice
>
> Use this section when a notebook needs reusable data loading, storage or batch processing.
>
> **Books** · [Reis & Housley · Fundamentals of Data Engineering](https://www.oreilly.com/library/view/fundamentals-of-data/9781098108298/) · [Kleppmann · Designing Data-Intensive Applications, 2017](https://www.oreilly.com/library/view/designing-data-intensive-applications/9781491903063/titlepage01.html) · [Petrov · Database Internals](https://www.oreilly.com/library/view/database-internals/9781492040330/) · [Kimball & Ross · The Data Warehouse Toolkit, 3e](https://www.kimballgroup.com/data-warehouse-business-intelligence-resources/books/data-warehouse-dw-toolkit/)
>
> **Practice** · [Python Data Science Handbook](https://jakevdp.github.io/PythonDataScienceHandbook/) · [Software Carpentry lessons](https://software-carpentry.org/lessons/index.html) · [Data Analysis with Python](https://courses.mooc.fi/org/uh-cs/courses/data-analysis-with-python-2024-2025)
>
> **Platforms** · [Big Data Platforms](https://big-data-platforms-25.mooc.fi/) · [Intro to Hadoop and MapReduce](https://www.udacity.com/course/intro-to-hadoop-and-mapreduce--ud617) · [ExamPro and freeCodeCamp · AWS CLF-C02 on YouTube](https://www.youtube.com/watch?v=NhDYbskXRgc)

> [!example]- 18 · Efficient ML, GPU programming and distributed systems
>
> Use a profiler to decide whether memory, compute or data loading is the bottleneck before scaling up.
>
> **Systems courses** · [CMU 15-779: Advanced ML Systems (LLM Edition)](https://www.csd.cmu.edu/course/15779/f25) · [Berkeley CS294-162: Machine Learning Systems](https://ucbsky.github.io/aisys-fa2024/) · [Columbia COMS 6998-013: High-Performance ML](https://www.cs.columbia.edu/~aa4870/high-performance-machine-learning) · [Cornell CS6787: Advanced ML Systems](https://www.cs.cornell.edu/courses/cs6787/2026sp/)
>
> **Efficiency courses** · [MIT · Designing Efficient Deep Learning Systems](https://professional.mit.edu/course-catalog/designing-efficient-deep-learning-systems) · [MIT 6.5940 · TinyML and Efficient Deep Learning](https://hanlab.mit.edu/courses/2024-fall-65940) · [CMU 10-414/714: Deep Learning Systems](https://dlsyscourse.org/) · [Georgia Tech CS 8803-SAL: Systems for AI — LLMs](https://oscar.gatech.edu/bprod/bwckctlg.p_disp_listcrse?crse_in=8803&schd_in=%25&subj_in=CS&term_in=202402) · [Georgia Tech CS 8803-EML: Efficient Machine Learning](https://www.cc.gatech.edu/approved-substitutions-specialization-machine-learning-electives)
>
> **GPU course, book and video** · [Caltech CS179](https://courses.cms.caltech.edu/cs179/) · Kirk, Hwu & El Hajj · Programming Massively Parallel Processors · [PMPP videos](https://www.youtube.com/channel/UC2Y6MNqiTwTrh-qPQHGIUyg) · [GPU MODE](https://www.youtube.com/@GPUMODE/videos) · [NVIDIA Deep Learning Summer Camp](https://github.com/DeepLearningDTU/nvidia_deep_learning_summercamp_2016)
>
> **Hardware** · [Inside the M4 Apple Neural Engine](https://maderix.substack.com/p/inside-the-m4-apple-neural-engine) · [Building a TPU from scratch](https://open.substack.com/pub/patricktoulme/p/i-built-a-tpu-from-scratch-rtl-mlir) · [Inside the chips](https://brrrviz.com/the-machine/inside-the-chips)
>
> **Deployment and scale** · [Full Stack Deep Learning](https://fullstackdeeplearning.com/course/2022/) · [Machine Learning at Scale](https://machinelearningatscale.com/) · [Meta's WebRTC modernization](https://engineering.fb.com/2026/04/09/developer-tools/escaping-the-fork-how-meta-modernized-webrtc-across-50-use-cases/)
>
> **Papers** · [Scaling Laws for Neural Language Models](https://arxiv.org/abs/2001.08361) · [GPipe](https://arxiv.org/abs/1811.06965)

### Research and professional practice

> [!example]- 19 · Research module, electives and writing
>
> Check the module description and supervisor expectations before committing to a thesis question.
>
> **BTU modules** · [14060 · Research Module in AI](https://www.b-tu.de/modul/14060) · [13906 · Data Exploration and System Management](https://www.b-tu.de/modul/13906) · [14731 · Operations Research and Data Science](https://www.b-tu.de/modul/14731) · [14906 · Language Models](https://www.b-tu.de/modul/14906)
>
> **Electives** · [13234 · Science communication](https://www.b-tu.de/modul/13234) · [14288 · Entrepreneurship and change](https://www.b-tu.de/modul/14288) · [14414 · Data analytics and process modelling](https://www.b-tu.de/modul/14414) · [13717 · Industrial decarbonisation](https://www.b-tu.de/modul/13717) · [13363 · German A1](https://www.b-tu.de/modul/13363)
>
> **Books** · Tufte · The Visual Display of Quantitative Information · Tufte · Data Analysis for Politics and Policy
>
> **Study and writing** · [How to ship](https://www.seangoedecke.com/how-to-ship) · [Learning how to learn](https://www.coursera.org/learn/learning-how-to-learn/home/module/1) · [Advice to young people](https://jxnl.co/writing/2024/06/01/advice-to-young-people/) · [Personal best](https://readsomethingwonderful.com/p/195/personal-best) · [Motivation and optimization](https://www.alexker.com/2021/05/23/on-motivation-and-optimization.html)
>
> **Reading lists** · [Top 30 papers](https://aman.ai/primers/ai/top-30-papers/) · [HuskyDoge's bookshelf](https://huskydoge.github.io/bookshelf/) · [Poojan Shah's book collection](https://poojancshah.github.io/book-collection.html) · [ML and statistics book reviews](https://merveenoyan.medium.com/my-reviews-on-machine-learning-data-science-and-statistics-books-d1d70924b3d) · [Good reads](https://www.aliua.me/writing/good-reads.html) · [Ilya Sutskever recommended reading](https://github.com/dzyim/ilya-sutskever-recommended-reading)

> [!example]- 20 · Project examples, community and careers
>
> Browse when packaging the project or looking for a research opportunity. Check dates on older listings.
>
> **Projects** · [NeurIPS competition hub](https://www.kaggle.com/page/neurips-2026) · [How to make a font](https://www.makingsoftware.com/chapters/how-to-make-a-font)
>
> **Job search** · [CS PhD industry job search](https://dyahadila.github.io/blog/2026/industry-job-search-cs-phd/) · [Alisa's job-search notes](https://alisawuffles.github.io/blog/job-search/) · [Amazon interview topics](https://www.amazon.jobs/content/en/how-we-hire/interview-prep/software-development-topics) · [Grind 75](https://www.techinterviewhandbook.org/grind75/) · [GrindMap](https://grindmap.xevrion.dev/)
>
> **Communities and opportunities** · [Google Summer of Code](https://summerofcode.withgoogle.com/) · [Hugging Face Builders](https://huggingface2.notion.site/Hugging-Face-Builders-31f1384ebcac809a93a8d3884584a0c5) · [Agent Community](https://agentcommunity.org/join) · [EleutherAI SOAR](https://www.eleuther.ai/soar) · [ALPI Lab open positions](https://sites.google.com/view/alpi-lab/open-positions)
>
> **Portfolio examples** · [ggrigorev.me](https://ggrigorev.me/) · [Laura Chen](https://www.laurachen.me/) · [Raj Working](https://rajworking.github.io/) · [Thomas Fel](https://thomasfel.me/) · [Yuntian Deng](https://yuntiandeng.com/) · [Daphne Demekas](https://daphnedemekas.com/) · [Misha Laskin](https://www.mishalaskin.com/posts)
