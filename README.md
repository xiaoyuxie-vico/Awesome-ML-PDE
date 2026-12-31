# Awesome ML for PDEs and ODEs

Benchmarks and selected research on machine learning for partial and ordinary differential equations.

[Benchmarks](#benchmarks) · [Task coverage](#task-coverage) · [Choosing a benchmark](#choosing-a-benchmark) · [Protocols and data](#protocols-and-data) · [Literature](#literature) · [Libraries](#libraries) · [Contributing](#contributing)

## Benchmarks

Benchmark names link to protocols and data. Venues link to papers. Star counts link to code.

| Benchmark | Scope and paper |
| :--- | :--- |
| [PDEBench](#bench-pdebench)<br>[![GitHub stars for pdebench/PDEBench](https://img.shields.io/github/stars/pdebench/PDEBench?style=flat-square&label=Stars)](https://github.com/pdebench/PDEBench) | Forward and inverse problems on 1D–3D grids. Vary initial states and PDE coefficients. [NeurIPS 2022](https://proceedings.neurips.cc/paper_files/paper/2022/hash/0a9747136d411fb83f0cf81820d44afb-Abstract-Datasets_and_Benchmarks.html) |
| [The Well](#bench-the-well)<br>[![GitHub stars for PolymathicAI/the_well](https://img.shields.io/github/stars/PolymathicAI/the_well?style=flat-square&label=Stars)](https://github.com/PolymathicAI/the_well) | Field forecasts on 16 datasets spanning 2D and 3D simulations. [NeurIPS 2024](https://proceedings.neurips.cc/paper_files/paper/2024/hash/4f9a5acd91ac76569f2fe291b1f4772b-Abstract-Datasets_and_Benchmarks_Track.html) |
| [APEBench](#bench-apebench)<br>[![GitHub stars for tum-pbs/apebench](https://img.shields.io/github/stars/tum-pbs/apebench?style=flat-square&label=Stars)](https://github.com/tum-pbs/apebench) | Autoregressive time stepping across 46 periodic PDE scenarios in 1D–3D. [NeurIPS 2024](https://proceedings.neurips.cc/paper_files/paper/2024/hash/d9875ebcf74bccdc5076acab0dbee62c-Abstract-Datasets_and_Benchmarks_Track.html) |
| [PDEGym](#bench-pdegym)<br>[![GitHub stars for camlab-ethz/poseidon](https://img.shields.io/github/stars/camlab-ethz/poseidon?style=flat-square&label=Stars)](https://github.com/camlab-ethz/poseidon) | Transfer learning on 15 downstream tasks with 2D fields. [NeurIPS 2024](https://proceedings.neurips.cc/paper_files/paper/2024/hash/84e1b1ec17bb11c57234e96433022a9a-Abstract-Conference.html) |
| [RealPDEBench](#bench-realpdebench)<br>[![GitHub stars for AI4Science-WestlakeU/RealPDEBench](https://img.shields.io/github/stars/AI4Science-WestlakeU/RealPDEBench?style=flat-square&label=Stars)](https://github.com/AI4Science-WestlakeU/RealPDEBench) | Simulation-to-experiment transfer across five flow and combustion scenarios. [ICLR 2026](https://proceedings.iclr.cc/paper_files/paper/2026/hash/aed13d8a5ee83a9c6880285b69d0ba81-Abstract-Conference.html) |
| [AirfRANS](#bench-airfrans)<br>[![GitHub stars for Extrality/AirfRANS](https://img.shields.io/github/stars/Extrality/AirfRANS?style=flat-square&label=Stars)](https://github.com/Extrality/AirfRANS) | Steady aerodynamics on 2D meshes from 1,000 airfoil simulations. [NeurIPS 2022](https://proceedings.neurips.cc/paper_files/paper/2022/hash/94ab7b23a345f93333eac8748a66c763-Abstract.html) |
| [DrivAerNet++](#bench-drivaernet-plus-plus)<br>[![GitHub stars for Mohamedelrefaie/DrivAerNet](https://img.shields.io/github/stars/Mohamedelrefaie/DrivAerNet?style=flat-square&label=Stars)](https://github.com/Mohamedelrefaie/DrivAerNet) | Drag and flow prediction from 3D vehicle geometry. [NeurIPS 2024](https://proceedings.neurips.cc/paper_files/paper/2024/hash/013cf29a9e68e4411d0593040a8a1eb3-Abstract.html) |
| [LagrangeBench](#bench-lagrangebench)<br>[![GitHub stars for tumaer/lagrangebench](https://img.shields.io/github/stars/tumaer/lagrangebench?style=flat-square&label=Stars)](https://github.com/tumaer/lagrangebench) | Particle rollouts on seven 2D and 3D fluid datasets. [NeurIPS 2023](https://proceedings.neurips.cc/paper_files/paper/2023/hash/ccac3b120c7dc86d45f56830732b62be-Abstract.html) |
| [Physiome-ODE](#bench-physiome-ode)<br>[![GitHub stars for kloetergensc/Physiome-ODE](https://img.shields.io/github/stars/kloetergensc/Physiome-ODE?style=flat-square&label=Stars)](https://github.com/kloetergensc/Physiome-ODE) | Irregular time series from 50 biological ODE models. [ICLR 2025](https://proceedings.iclr.cc/paper_files/paper/2025/hash/565f995643da6329cec701f26f8579f5-Abstract-Conference.html) |
| [ODEBench](#bench-odebench)<br>[![GitHub stars for GPBench/ODEBench](https://img.shields.io/github/stars/GPBench/ODEBench?style=flat-square&label=Stars)](https://github.com/GPBench/ODEBench) | Symbolic discovery on 63 ODEs with 1–4 variables and two initial conditions per system. [ICLR 2024](https://proceedings.iclr.cc/paper_files/paper/2024/hash/5ed5c3c846f684a54975ad7a2525199f-Abstract-Conference.html) |
| [MDBench](#bench-mdbench)<br>[![GitHub stars for gryaklab/mdbench](https://img.shields.io/github/stars/gryaklab/mdbench?style=flat-square&label=Stars)](https://github.com/gryaklab/mdbench) | Equation recovery on 63 ODEs and 14 PDEs, with and without noise. [AAAI 2026](https://doi.org/10.1609/aaai.v40i24.39056) |

### Task coverage

| Evaluation | Benchmarks |
| :--- | :--- |
| Forward prediction | All except ODEBench and MDBench. Includes solution fields, scalar outputs and forecasts. |
| Inverse problems | PDEBench recovers unknown inputs or parameters for a known equation. |
| Equation discovery | ODEBench and MDBench identify the governing equation. |
| Autoregressive rollout | PDEBench, The Well, APEBench and LagrangeBench. Selected tasks in PDEGym and RealPDEBench also feed predictions back into the model. |
| Out-of-distribution tests | PDEGym tests new physics, RealPDEBench tests a change of data source and AirfRANS tests new flow conditions. ODEBench varies only the initial condition. |
| Experimental data | RealPDEBench pairs measurements with simulations. The other suites use synthetic data. |

### Choosing a benchmark

| Benchmark | Use case and limitation |
| :--- | :--- |
| PDEBench | **Test forward and inverse methods on the same equations.** A PINN fitted to each case incurs a new optimization cost for every test input. |
| The Well | **Test one architecture across diverse physics.** The full collection is about 15 TB. Averages can hide failures on individual variables. |
| APEBench | **Isolate the cause of long-term rollout error.** Periodic grids leave wall and inflow conditions untested. |
| PDEGym | **Measure gains from pretraining at small sample sizes.** Adaptation curves depend on pretraining exposure, compute and the chosen reference model. |
| RealPDEBench | **Measure how simulation training transfers to experiments.** Sensor noise and alignment affect the gap. Earlier FSI splits contain overlapping samples. |
| AirfRANS | **Separate data scarcity from extrapolation in airfoil flow.** A low volume error can coexist with poor surface pressure and drag estimates. |
| DrivAerNet++ | **Compare 3D shape representations for drag prediction.** A scalar drag score gives little evidence about local flow quality. The complete release is about 39 TB. |
| LagrangeBench | **Test particle transport, free surfaces and energy drift.** Similar particle distributions can conceal large errors in individual trajectories. |
| Physiome-ODE | **Forecast sparsely observed biological dynamics.** All observations are synthetic. The protocol evaluates forecasting accuracy only. |
| ODEBench | **Test whether an inferred ODE predicts a second trajectory.** Different equations can fit similar trajectories. A new initial state is a limited transfer test. |
| MDBench | **Check recovery of governing terms and coefficients.** Derivative estimation and candidate libraries can change the ranking under noise. |

**For a fair comparison**, match data versions, splits, resolution and forecast horizon. Report training cost separately from inference. For discovery, score equation recovery alongside predictive error.

### Protocols and data

#### PDEs and fluid dynamics

<a name="bench-pdebench"></a>

<details>
<summary><strong>PDEBench</strong> · Forward & inverse</summary>

[Paper](https://proceedings.neurips.cc/paper_files/paper/2022/hash/0a9747136d411fb83f0cf81820d44afb-Abstract-Datasets_and_Benchmarks.html) · [HDF5 datasets](https://doi.org/10.18419/darus-2986) · [![GitHub stars for pdebench/PDEBench](https://img.shields.io/github/stars/pdebench/PDEBench?style=flat-square&label=Stars)](https://github.com/pdebench/PDEBench)

| Evaluation | Details |
| :--- | :--- |
| Data | Advection, Burgers, Darcy flow and Navier–Stokes. The 1D Burgers case has periodic boundaries. The 2D Darcy case prescribes zero boundary values. The diffusion–sorption data have 1,024 spatial points and 501 time samples, with a 101-sample variant. |
| Protocol | Hold out complete simulations. Match viscosity, resolution and input history. For the inverse test, recover the initial state from later observations. |
| Metrics | Report normalized RMSE with maximum, boundary and spectral errors. For inversion, also score the reconstructed initial state. |
| Baselines | FNO, U-Net and PINNs. Separate training, per-case fitting and inference time. |

</details>

<a name="bench-the-well"></a>

<details>
<summary><strong>The Well</strong> · Field forecasting</summary>

[Paper](https://proceedings.neurips.cc/paper_files/paper/2024/hash/4f9a5acd91ac76569f2fe291b1f4772b-Abstract-Datasets_and_Benchmarks_Track.html) · [HDF5 datasets](https://huggingface.co/collections/polymathic-ai/the-well-67e129f4ca23e0447395d74c) · [![GitHub stars for PolymathicAI/the_well](https://img.shields.io/github/stars/PolymathicAI/the_well?style=flat-square&label=Stars)](https://github.com/PolymathicAI/the_well)

| Evaluation | Details |
| :--- | :--- |
| Data | 16 simulation datasets spanning fluids, astrophysics and reaction–diffusion. Grid size, boundaries and field units vary by dataset. |
| Protocol | Use the released splits and boundary metadata. Report one-step prediction separately from autoregressive windows at steps 6–12 and 13–30 where available. |
| Metrics | Variance-scaled RMSE (VRMSE) by field and time window. A constant prediction at the reference mean gives a score of 1. |
| Baselines | FNO, tensorized FNO, U-Net and ConvNeXt U-Net. Start with one dataset and stream the fields needed for the task. |

</details>

<a name="bench-apebench"></a>

<details>
<summary><strong>APEBench</strong> · Time stepping</summary>

[Paper](https://proceedings.neurips.cc/paper_files/paper/2024/hash/d9875ebcf74bccdc5076acab0dbee62c-Abstract-Datasets_and_Benchmarks_Track.html) · [Generator documentation](https://tum-pbs.github.io/apebench/) · [![GitHub stars for tum-pbs/apebench](https://img.shields.io/github/stars/tum-pbs/apebench?style=flat-square&label=Stars)](https://github.com/tum-pbs/apebench)

| Evaluation | Details |
| :--- | :--- |
| Data | A JAX pseudo-spectral solver generates trajectories on periodic domains. The suite includes advection, diffusion and chaotic dynamics. |
| Protocol | Fix the scenario, grid, time step and initial-condition seeds. Vary one factor, such as the number of training steps unrolled. |
| Metrics | Plot mean normalized RMSE against physical time. Equal step counts can correspond to different forecast horizons. |
| Baselines | Compare a learned time stepper with a coarse solver and a learned correction to that solver. |

</details>

<a name="bench-pdegym"></a>

<details>
<summary><strong>PDEGym</strong> · Transfer learning</summary>

[Paper](https://proceedings.neurips.cc/paper_files/paper/2024/hash/84e1b1ec17bb11c57234e96433022a9a-Abstract-Conference.html) · [Downstream data](https://huggingface.co/collections/camlab-ethz/poseidon-downstream-tasks-664fa237cd6b0c097971ef14) · [![GitHub stars for camlab-ethz/poseidon](https://img.shields.io/github/stars/camlab-ethz/poseidon?style=flat-square&label=Stars)](https://github.com/camlab-ethz/poseidon)

| Evaluation | Details |
| :--- | :--- |
| Data | 15 tasks including fluid flow, wave propagation and elliptic problems. The steady Euler airfoil task uses a 128 × 128 grid. The [pretraining collection](https://huggingface.co/collections/camlab-ethz/poseidon-664fa125729c53d8607e209a) documents prior exposure. |
| Protocol | Match downstream training sizes and test snapshots. Identify which physics appeared in pretraining and whether inference is direct or autoregressive. |
| Metrics | Plot median relative L¹ error versus downstream samples. For efficiency ratios, state the target error and reference model. |
| Baselines | Poseidon, CNO and FNO. Compare fine-tuning with training from scratch at the same data budget. |

</details>

<a name="bench-realpdebench"></a>

<details>
<summary><strong>RealPDEBench</strong> · Simulation to experiment</summary>

[Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/aed13d8a5ee83a9c6880285b69d0ba81-Abstract-Conference.html) · [Data and split files](https://huggingface.co/datasets/AI4Science-WestlakeU/RealPDEBench) · [![GitHub stars for AI4Science-WestlakeU/RealPDEBench](https://img.shields.io/github/stars/AI4Science-WestlakeU/RealPDEBench?style=flat-square&label=Stars)](https://github.com/AI4Science-WestlakeU/RealPDEBench)

| Evaluation | Details |
| :--- | :--- |
| Data | Cylinder wake, controlled cylinder, fluid–structure interaction (FSI), foil and combustion. Cylinder pairs 92 measured trajectories at 128 × 256 with 92 simulations at 64 × 128. |
| Protocol | Compare simulation training, measurement training and transfer with a fixed measured-data budget. Keep in-distribution and held-out conditions separate. |
| Metrics | Report RMSE, relative L² and spectral error. For Cylinder, also track degradation over repeated prediction rounds. |
| Baselines | FNO and DeepONet are among ten baselines. Use [v2.0.2](https://huggingface.co/datasets/AI4Science-WestlakeU/RealPDEBench#fsi-index-fix) for new FSI experiments. It fixes split overlap. The earlier v2.0.1 release corrected unit conversions. |

</details>

<a name="bench-airfrans"></a>

<details>
<summary><strong>AirfRANS</strong> · Steady aerodynamics</summary>

[Paper](https://proceedings.neurips.cc/paper_files/paper/2022/hash/94ab7b23a345f93333eac8748a66c763-Abstract.html) · [Data and loader](https://airfrans.readthedocs.io/en/latest/) · [![GitHub stars for Extrality/AirfRANS](https://img.shields.io/github/stars/Extrality/AirfRANS?style=flat-square&label=Stars)](https://github.com/Extrality/AirfRANS)

| Evaluation | Details |
| :--- | :--- |
| Data | 1,000 steady Reynolds-averaged Navier–Stokes simulations around airfoils. Predict velocity, pressure and turbulent viscosity on unstructured meshes. |
| Protocol | Full and scarce training sets share a test set. The two extrapolation tasks hold out Reynolds numbers and angles of attack separately. |
| Metrics | Pair field MSE with relative lift and drag errors. Use Spearman correlation to check whether the model ranks designs correctly. |
| Baselines | PointNet, GraphSAGE and graph U-Net. The authors document a correction to the original experiments in the [revised paper](https://arxiv.org/abs/2212.07564). |

</details>

<a name="bench-drivaernet-plus-plus"></a>

<details>
<summary><strong>DrivAerNet++</strong> · Vehicle aerodynamics</summary>

[Paper](https://proceedings.neurips.cc/paper_files/paper/2024/hash/013cf29a9e68e4411d0593040a8a1eb3-Abstract.html) · [Harvard Dataverse](https://dataverse.harvard.edu/dataverse/DrivAerNet) · [![GitHub stars for Mohamedelrefaie/DrivAerNet](https://img.shields.io/github/stars/Mohamedelrefaie/DrivAerNet?style=flat-square&label=Stars)](https://github.com/Mohamedelrefaie/DrivAerNet)

| Evaluation | Details |
| :--- | :--- |
| Data | The paper reports 8,000 car designs. The repository describes 8,150. Record the release, design IDs and modalities used. |
| Protocol | Split by vehicle design before sampling points or views. Match point count, sampling strategy and geometry normalization. |
| Metrics | Report drag MAE and R² for regression. Evaluate surface pressure or volume fields separately when available. |
| Baselines | Use PointNet as a point-cloud reference. For drag alone, select geometry and coefficient files before downloading volume fields. |

</details>

<a name="bench-lagrangebench"></a>

<details>
<summary><strong>LagrangeBench</strong> · Particle dynamics</summary>

[Paper](https://proceedings.neurips.cc/paper_files/paper/2023/hash/ccac3b120c7dc86d45f56830732b62be-Abstract.html) · [Zenodo data](https://doi.org/10.5281/zenodo.10021925) · [![GitHub stars for tumaer/lagrangebench](https://img.shields.io/github/stars/tumaer/lagrangebench?style=flat-square&label=Stars)](https://github.com/tumaer/lagrangebench)

| Evaluation | Details |
| :--- | :--- |
| Data | Seven smoothed particle hydrodynamics datasets include periodic Taylor–Green vortices, wall-bounded cavity flow and free-surface dam breaks. |
| Protocol | Use the supplied trajectory splits. Match history length, neighbor radius, time step and rollout length for each case. |
| Metrics | Position MSE tracks individual particles. Sinkhorn distance compares clouds. Kinetic energy error reveals drift. |
| Baselines | GNS and SEGNN. Check the periodic distance convention and treatment of wall particles before comparing errors. |

</details>

#### ODE forecasting

<a name="bench-physiome-ode"></a>

<details>
<summary><strong>Physiome-ODE</strong> · Irregular forecasting</summary>

[Paper](https://proceedings.iclr.cc/paper_files/paper/2025/hash/565f995643da6329cec701f26f8579f5-Abstract-Conference.html) · [Zenodo data](https://zenodo.org/records/11492058) · [![GitHub stars for kloetergensc/Physiome-ODE](https://img.shields.io/github/stars/kloetergensc/Physiome-ODE?style=flat-square&label=Stars)](https://github.com/kloetergensc/Physiome-ODE)

| Evaluation | Details |
| :--- | :--- |
| Data | 50 datasets simulated from biological ODE models, with irregular observations of multiple state variables. |
| Protocol | Use the first half of each trajectory to forecast the second. Follow the five folds with 70% training, 20% validation and 10% testing, including the observation masks. |
| Metrics | Report test MSE across folds for each model system. Keep the observed fraction and forecasting interval fixed. |
| Baselines | GRU-ODE-Bayes, LinODEnet, CRU and GraFITi. Include a constant predictor to identify nearly stationary trajectories. |

</details>

#### Discovery benchmarks

<a name="bench-odebench"></a>

<details>
<summary><strong>ODEBench</strong> · ODE discovery</summary>

[Paper](https://proceedings.iclr.cc/paper_files/paper/2024/hash/5ed5c3c846f684a54975ad7a2525199f-Abstract-Conference.html) · [Standalone generator](https://github.com/GPBench/ODEBench) · [![GitHub stars for GPBench/ODEBench](https://img.shields.io/github/stars/GPBench/ODEBench?style=flat-square&label=Stars)](https://github.com/GPBench/ODEBench)

| Evaluation | Details |
| :--- | :--- |
| Data | 63 systems, including four chaotic examples. Each specifies parameters and two initial conditions. Introduced with ODEFormer. |
| Protocol | Fit one observed trajectory. Integrate the inferred equation from both the original and the second initial condition. Match observation noise and subsampling. |
| Metrics | Compare trajectory R² for reconstruction and generalization. Report failed integrations and inference time alongside the scores. |
| Baselines | ODEFormer, SINDy and ProGED. Fix the integration horizon, especially for chaotic systems. |

</details>

<a name="bench-mdbench"></a>

<details>
<summary><strong>MDBench</strong> · Equation discovery</summary>

[Paper](https://doi.org/10.1609/aaai.v40i24.39056) · [NPZ data](https://doi.org/10.5281/zenodo.17611099) · [![GitHub stars for gryaklab/mdbench](https://img.shields.io/github/stars/gryaklab/mdbench?style=flat-square&label=Stars)](https://github.com/gryaklab/mdbench)

| Evaluation | Details |
| :--- | :--- |
| Data | 63 ODE systems and 14 PDE systems, including Korteweg–de Vries and Kuramoto–Sivashinsky. The study compares 12 algorithms across the two families. |
| Protocol | Separate clean and noisy data. To isolate the regression step, hold the derivative estimator and candidate library fixed where applicable. |
| Metrics | Report test derivative NMSE, expression complexity and full recovery. The paper uses a ±5% coefficient tolerance for full recovery. |
| Baselines | SINDy, PDE-FIND, WSINDy and PySR. Count failed fits explicitly and distinguish missing terms from coefficient error. |

</details>

## Literature

| Research area | Topics |
| :--- | :--- |
| [Physics-informed learning](#physics-informed-learning) | Residual and variational methods · Discretization and training |
| [Neural operators](#neural-operators) | Function spaces and operator architectures · Attention and geometry |
| [Neural ODEs and dynamical systems](#neural-odes-and-dynamical-systems) | Continuous-depth models and irregular observations · Gradient computation · Hamiltonian and Koopman dynamics |
| [Equation discovery](#equation-discovery) | Sparse regression and dimensional analysis · Neural and symbolic identification |
| [Neural and hybrid solvers](#neural-and-hybrid-solvers) | Graphs and attention on irregular domains · Spatial discretization and solver acceleration · Multiscale time stepping and rollouts |
| [Scientific foundation models](#scientific-foundation-models) | Pretraining and transfer across PDEs · In-context learning and ODE inference |
| [Inverse problems and generative models](#inverse-problems-and-generative-models) | Field reconstruction and data assimilation · Conditional generation and posterior inference |
| [Theory and analysis](#theory-and-analysis) | Approximation and complexity · Convergence and generalization |

Star counts link to implementations or maintained libraries and cover the entire repository.

### Physics-informed learning

#### Residual and variational methods

| Method | Paper and venue |
| :--- | :--- |
| PINNs<br>[![GitHub stars for maziarraissi/PINNs](https://img.shields.io/github/stars/maziarraissi/PINNs?style=flat-square&label=Stars)](https://github.com/maziarraissi/PINNs) | [Physics-informed neural networks: A deep learning framework for solving forward and inverse problems involving nonlinear partial differential equations](https://doi.org/10.1016/j.jcp.2018.10.045) · *JCP 2019* |
| Deep Ritz | [The Deep Ritz Method: A Deep Learning-Based Numerical Algorithm for Solving Variational Problems](https://doi.org/10.1007/s40304-018-0127-z) · *Commun. Math. Stat. 2018* |
| gPINN<br>[![GitHub stars for lu-group/gpinn](https://img.shields.io/github/stars/lu-group/gpinn?style=flat-square&label=Stars)](https://github.com/lu-group/gpinn) | [Gradient-enhanced physics-informed neural networks for forward and inverse PDE problems](https://doi.org/10.1016/j.cma.2022.114823) · *CMAME 2022* |
| SPINN<br>[![GitHub stars for stnamjef/SPINN](https://img.shields.io/github/stars/stnamjef/SPINN?style=flat-square&label=Stars)](https://github.com/stnamjef/SPINN) | [Separable Physics-Informed Neural Networks](https://proceedings.neurips.cc/paper_files/paper/2023/hash/4af827e7d0b7bdae6097d44977e87534-Abstract-Conference.html) · *NeurIPS 2023* |

#### Discretization and training

| Method | Paper and venue |
| :--- | :--- |
| DT-PINN<br>[![GitHub stars for ShankarLab/dt-pinn](https://img.shields.io/github/stars/ShankarLab/dt-pinn?style=flat-square&label=Stars)](https://github.com/ShankarLab/dt-pinn) | [Accelerated Training of Physics-Informed Neural Networks (PINNs) using Meshless Discretizations](https://proceedings.neurips.cc/paper_files/paper/2022/hash/0764db1151b936aca59249e2c1386101-Abstract-Conference.html) · *NeurIPS 2022* |
| Learnable quadrature<br>[![GitHub stars for vsingh-group/learn-quad](https://img.shields.io/github/stars/vsingh-group/learn-quad?style=flat-square&label=Stars)](https://github.com/vsingh-group/learn-quad) | [PINNs with Learnable Quadrature](https://proceedings.neurips.cc/paper_files/paper/2025/hash/382b95a6580cfb0b5ca33c74b4e0e770-Abstract-Conference.html) · *NeurIPS 2025* |
| Training failures<br>[![GitHub stars for a1k12/characterizing-pinns-failure-modes](https://img.shields.io/github/stars/a1k12/characterizing-pinns-failure-modes?style=flat-square&label=Stars)](https://github.com/a1k12/characterizing-pinns-failure-modes) | [Characterizing possible failure modes in physics-informed neural networks](https://proceedings.neurips.cc/paper/2021/hash/df438e5206f31600e6ae4af72f2725f1-Abstract.html) · *NeurIPS 2021* |
| Numerical precision<br>[![GitHub stars for miniHuiHui/PINN_FP64](https://img.shields.io/github/stars/miniHuiHui/PINN_FP64?style=flat-square&label=Stars)](https://github.com/miniHuiHui/PINN_FP64) | [FP64 is All You Need: Rethinking Failure Modes in Physics-Informed Neural Networks](https://proceedings.neurips.cc/paper_files/paper/2025/hash/d274ea8b3c7f526f79ac9ce75ee3c8df-Abstract-Conference.html) · *NeurIPS 2025* |

### Neural operators

#### Function spaces and operator architectures

| Method | Paper and venue |
| :--- | :--- |
| DeepONet<br>[![GitHub stars for lululxvi/deeponet](https://img.shields.io/github/stars/lululxvi/deeponet?style=flat-square&label=Stars)](https://github.com/lululxvi/deeponet) | [Learning nonlinear operators via DeepONet based on the universal approximation theorem of operators](https://doi.org/10.1038/s42256-021-00302-5) · *Nat. Mach. Intell. 2021* |
| FNO<br>[![GitHub stars for neuraloperator/neuraloperator](https://img.shields.io/github/stars/neuraloperator/neuraloperator?style=flat-square&label=Stars)](https://github.com/neuraloperator/neuraloperator) | [Fourier Neural Operator for Parametric Partial Differential Equations](https://openreview.net/forum?id=c8P9NQVtmnO) · *ICLR 2021* |
| MIONet<br>[![GitHub stars for lu-group/mionet](https://img.shields.io/github/stars/lu-group/mionet?style=flat-square&label=Stars)](https://github.com/lu-group/mionet) | [MIONet: Learning Multiple-Input Operators via Tensor Product](https://doi.org/10.1137/22M1477751) · *SIAM J. Sci. Comput. 2022* |
| Neural operators<br>[![GitHub stars for neuraloperator/neuraloperator](https://img.shields.io/github/stars/neuraloperator/neuraloperator?style=flat-square&label=Stars)](https://github.com/neuraloperator/neuraloperator) | [Neural Operator: Learning Maps Between Function Spaces With Applications to PDEs](https://jmlr.org/papers/v24/21-1524.html) · *JMLR 2023* |
| CNO<br>[![GitHub stars for camlab-ethz/ConvolutionalNeuralOperator](https://img.shields.io/github/stars/camlab-ethz/ConvolutionalNeuralOperator?style=flat-square&label=Stars)](https://github.com/camlab-ethz/ConvolutionalNeuralOperator) | [Convolutional Neural Operators for robust and accurate learning of PDEs](https://proceedings.neurips.cc/paper/2023/hash/f3c1951b34f7f55ffaecada7fde6bd5a-Abstract-Conference.html) · *NeurIPS 2023* |

#### Attention and geometry

| Method | Paper and venue |
| :--- | :--- |
| Galerkin Transformer<br>[![GitHub stars for scaomath/galerkin-transformer](https://img.shields.io/github/stars/scaomath/galerkin-transformer?style=flat-square&label=Stars)](https://github.com/scaomath/galerkin-transformer) | [Choose a Transformer: Fourier or Galerkin](https://proceedings.neurips.cc/paper_files/paper/2021/hash/d0921d442ee91b896ad95059d13df618-Abstract.html) · *NeurIPS 2021* |
| GINO<br>[![GitHub stars for neuraloperator/neuraloperator](https://img.shields.io/github/stars/neuraloperator/neuraloperator?style=flat-square&label=Stars)](https://github.com/neuraloperator/neuraloperator) | [Geometry-Informed Neural Operator for Large-Scale 3D PDEs](https://proceedings.neurips.cc/paper_files/paper/2023/hash/70518ea42831f02afc3a2828993935ad-Abstract-Conference.html) · *NeurIPS 2023* |
| CORAL<br>[![GitHub stars for LouisSerrano/coral](https://img.shields.io/github/stars/LouisSerrano/coral?style=flat-square&label=Stars)](https://github.com/LouisSerrano/coral) | [Operator Learning with Neural Fields: Tackling PDEs on General Geometries](https://proceedings.neurips.cc/paper_files/paper/2023/hash/df54302388bbc145aacaa1a54a4a5933-Abstract.html) · *NeurIPS 2023* |
| Latent neural operator<br>[![GitHub stars for L-I-M-I-T/LatentNeuralOperator](https://img.shields.io/github/stars/L-I-M-I-T/LatentNeuralOperator?style=flat-square&label=Stars)](https://github.com/L-I-M-I-T/LatentNeuralOperator) | [Latent Neural Operator for Solving Forward and Inverse PDE Problems](https://proceedings.neurips.cc/paper_files/paper/2024/hash/39f6d5c2e310a5a629dcfc4d517aa0d1-Abstract-Conference.html) · *NeurIPS 2024* |

### Neural ODEs and dynamical systems

#### Continuous-depth models and irregular observations

| Method | Paper and venue |
| :--- | :--- |
| Neural ODE<br>[![GitHub stars for rtqichen/torchdiffeq](https://img.shields.io/github/stars/rtqichen/torchdiffeq?style=flat-square&label=Stars)](https://github.com/rtqichen/torchdiffeq) | [Neural Ordinary Differential Equations](https://papers.nips.cc/paper_files/paper/2018/hash/69386f6bb1dfed68692a24c8686939b9-Abstract.html) · *NeurIPS 2018* |
| ANODE<br>[![GitHub stars for EmilienDupont/augmented-neural-odes](https://img.shields.io/github/stars/EmilienDupont/augmented-neural-odes?style=flat-square&label=Stars)](https://github.com/EmilienDupont/augmented-neural-odes) | [Augmented Neural ODEs](https://papers.nips.cc/paper_files/paper/2019/hash/21be9a4bd4f81549a9d1d241981cec3c-Abstract.html) · *NeurIPS 2019* |
| Latent ODE<br>[![GitHub stars for YuliaRubanova/latent_ode](https://img.shields.io/github/stars/YuliaRubanova/latent_ode?style=flat-square&label=Stars)](https://github.com/YuliaRubanova/latent_ode) | [Latent Ordinary Differential Equations for Irregularly-Sampled Time Series](https://proceedings.neurips.cc/paper/2019/hash/42a6845a557bef704ad8ac9cb4461d43-Abstract.html) · *NeurIPS 2019* |
| RNODE<br>[![GitHub stars for cfinlay/ffjord-rnode](https://img.shields.io/github/stars/cfinlay/ffjord-rnode?style=flat-square&label=Stars)](https://github.com/cfinlay/ffjord-rnode) | [How to Train Your Neural ODE: the World of Jacobian and Kinetic Regularization](https://proceedings.mlr.press/v119/finlay20a.html) · *ICML 2020* |

#### Gradient computation

| Method | Paper and venue |
| :--- | :--- |
| Checkpoint adjoint<br>[![GitHub stars for juntang-zhuang/torch_ACA](https://img.shields.io/github/stars/juntang-zhuang/torch_ACA?style=flat-square&label=Stars)](https://github.com/juntang-zhuang/torch_ACA) | [Adaptive Checkpoint Adjoint Method for Gradient Estimation in Neural ODE](https://proceedings.mlr.press/v119/zhuang20a.html) · *ICML 2020* |
| Symplectic adjoint<br>[![GitHub stars for tksmatsubara/symplectic-adjoint-method](https://img.shields.io/github/stars/tksmatsubara/symplectic-adjoint-method?style=flat-square&label=Stars)](https://github.com/tksmatsubara/symplectic-adjoint-method) | [Symplectic Adjoint Method for Exact Gradient of Neural ODE with Minimal Memory](https://proceedings.neurips.cc/paper/2021/hash/adf8d7f8c53c8688e63a02bfb3055497-Abstract.html) · *NeurIPS 2021* |

#### Hamiltonian and Koopman dynamics

| Method | Paper and venue |
| :--- | :--- |
| HNN<br>[![GitHub stars for greydanus/hamiltonian-nn](https://img.shields.io/github/stars/greydanus/hamiltonian-nn?style=flat-square&label=Stars)](https://github.com/greydanus/hamiltonian-nn) | [Hamiltonian Neural Networks](https://proceedings.neurips.cc/paper_files/paper/2019/hash/26cd8ecadce0d4efd6cc8a8725cbd1f8-Abstract.html) · *NeurIPS 2019* |
| GFNN | [Data-driven Prediction of General Hamiltonian Dynamics via Learning Exactly-Symplectic Maps](https://proceedings.mlr.press/v139/chen21r.html) · *ICML 2021* |
| Deep Koopman<br>[![GitHub stars for BethanyL/DeepKoopman](https://img.shields.io/github/stars/BethanyL/DeepKoopman?style=flat-square&label=Stars)](https://github.com/BethanyL/DeepKoopman) | [Deep learning for universal linear embeddings of nonlinear dynamics](https://doi.org/10.1038/s41467-018-07210-0) · *Nat. Commun. 2018* |

### Equation discovery

PDE-FIND selects terms from a candidate library. WSINDy uses weak derivatives to limit noise amplification. PDE-Net learns differential filters, while UNIDE shares term selection across PDE families. Compare [MDBench](#bench-mdbench) for structural recovery and [ODEBench](#bench-odebench) for trajectory generalization.

#### Sparse regression and dimensional analysis

| Method | Paper and venue |
| :--- | :--- |
| SINDy<br>[![GitHub stars for dynamicslab/pysindy](https://img.shields.io/github/stars/dynamicslab/pysindy?style=flat-square&label=Stars)](https://github.com/dynamicslab/pysindy) | [Discovering governing equations from data by sparse identification of nonlinear dynamical systems](https://doi.org/10.1073/pnas.1517384113) · *PNAS 2016* |
| Dimensionless learning<br>[![GitHub stars for xiaoyuxie-vico/PyDimension](https://img.shields.io/github/stars/xiaoyuxie-vico/PyDimension?style=flat-square&label=Stars)](https://github.com/xiaoyuxie-vico/PyDimension) | [Data-driven discovery of dimensionless numbers and governing laws from scarce measurements](https://doi.org/10.1038/s41467-022-35084-w) · *Nat. Commun. 2022* |
| PDE-FIND<br>[![GitHub stars for snagcliffs/PDE-FIND](https://img.shields.io/github/stars/snagcliffs/PDE-FIND?style=flat-square&label=Stars)](https://github.com/snagcliffs/PDE-FIND) | [Data-driven discovery of partial differential equations](https://doi.org/10.1126/sciadv.1602614) · *Sci. Adv. 2017* |
| WSINDy<br>[![GitHub stars for MathBioCU/WSINDy_PDE](https://img.shields.io/github/stars/MathBioCU/WSINDy_PDE?style=flat-square&label=Stars)](https://github.com/MathBioCU/WSINDy_PDE) | [Weak SINDy for partial differential equations](https://doi.org/10.1016/j.jcp.2021.110525) · *JCP 2021* |

#### Neural and symbolic identification

| Method | Paper and venue |
| :--- | :--- |
| PDE-Net<br>[![GitHub stars for ZichaoLong/PDE-Net](https://img.shields.io/github/stars/ZichaoLong/PDE-Net?style=flat-square&label=Stars)](https://github.com/ZichaoLong/PDE-Net/tree/PDE-Net) | [PDE-Net: Learning PDEs from Data](https://proceedings.mlr.press/v80/long18a.html) · *ICML 2018* |
| UNIDE | [UNIDE: Cross-PDE Learning for Noise-Robust Discovery of Governing Equations](https://arxiv.org/abs/2611.20678) · *arXiv 2026* |
| PDE-Net 2.0<br>[![GitHub stars for ZichaoLong/PDE-Net](https://img.shields.io/github/stars/ZichaoLong/PDE-Net?style=flat-square&label=Stars)](https://github.com/ZichaoLong/PDE-Net/tree/PDE-Net-2.0) | [PDE-Net 2.0: Learning PDEs from data with a numeric-symbolic hybrid deep network](https://doi.org/10.1016/j.jcp.2019.108925) · *JCP 2019* |
| DeepMoD<br>[![GitHub stars for PhIMaL/DeePyMoD](https://img.shields.io/github/stars/PhIMaL/DeePyMoD?style=flat-square&label=Stars)](https://github.com/PhIMaL/DeePyMoD) | [DeepMoD: Deep learning for model discovery in noisy data](https://doi.org/10.1016/j.jcp.2020.109985) · *JCP 2021* |
| DLGA-PDE | [DLGA-PDE: Discovery of PDEs with incomplete candidate library via combination of deep learning and genetic algorithm](https://www.sciencedirect.com/science/article/pii/S0021999120303582) · *JCP 2020* |
| ODEFormer<br>[![GitHub stars for sdascoli/odeformer](https://img.shields.io/github/stars/sdascoli/odeformer?style=flat-square&label=Stars)](https://github.com/sdascoli/odeformer) | [ODEFormer: Symbolic Regression of Dynamical Systems with Transformers](https://proceedings.iclr.cc/paper_files/paper/2024/hash/5ed5c3c846f684a54975ad7a2525199f-Abstract-Conference.html) · *ICLR 2024* |

### Neural and hybrid solvers

#### Graphs and attention on irregular domains

| Method | Paper and venue |
| :--- | :--- |
| GNS<br>[![GitHub stars for google-deepmind/deepmind-research](https://img.shields.io/github/stars/google-deepmind/deepmind-research?style=flat-square&label=Stars)](https://github.com/google-deepmind/deepmind-research/tree/master/learning_to_simulate) | [Learning to Simulate Complex Physics with Graph Networks](https://proceedings.mlr.press/v119/sanchez-gonzalez20a.html) · *ICML 2020* |
| MeshGraphNets<br>[![GitHub stars for google-deepmind/deepmind-research](https://img.shields.io/github/stars/google-deepmind/deepmind-research?style=flat-square&label=Stars)](https://github.com/google-deepmind/deepmind-research/tree/master/meshgraphnets) | [Learning Mesh-Based Simulation with Graph Networks](https://openreview.net/forum?id=roNqYL0_XP) · *ICLR 2021* |
| Transolver<br>[![GitHub stars for thuml/Transolver](https://img.shields.io/github/stars/thuml/Transolver?style=flat-square&label=Stars)](https://github.com/thuml/Transolver) | [Transolver: A Fast Transformer Solver for PDEs on General Geometries](https://proceedings.mlr.press/v235/wu24r.html) · *ICML 2024* |
| Transolver++<br>[![GitHub stars for thuml/Transolver_plus](https://img.shields.io/github/stars/thuml/Transolver_plus?style=flat-square&label=Stars)](https://github.com/thuml/Transolver_plus) | [Transolver++: An Accurate Neural Solver for PDEs on Million-Scale Geometries](https://proceedings.mlr.press/v267/luo25o.html) · *ICML 2025* |

#### Spatial discretization and solver acceleration

| Method | Paper and venue |
| :--- | :--- |
| HiDeNN | [Hierarchical Deep Learning Neural Network (HiDeNN): An artificial intelligence (AI) framework for computational science and engineering](https://doi.org/10.1016/j.cma.2020.113452) · *CMAME 2021* |
| C-HiDeNN-TD | [Convolutional Hierarchical Deep Learning Neural Networks-Tensor Decomposition (C-HiDeNN-TD): a scalable surrogate modeling approach for large-scale physical systems](https://arxiv.org/abs/2409.00329) · *arXiv 2024* |
| Learned multigrid<br>[![GitHub stars for danielgreenfeld3/Learning-to-optimize-multigrid-solvers](https://img.shields.io/github/stars/danielgreenfeld3/Learning-to-optimize-multigrid-solvers?style=flat-square&label=Stars)](https://github.com/danielgreenfeld3/Learning-to-optimize-multigrid-solvers) | [Learning to Optimize Multigrid PDE Solvers](https://proceedings.mlr.press/v97/greenfeld19a.html) · *ICML 2019* |
| TBNN<br>[![GitHub stars for sandialabs/tbnn](https://img.shields.io/github/stars/sandialabs/tbnn?style=flat-square&label=Stars)](https://github.com/sandialabs/tbnn) | [Reynolds averaged turbulence modelling using deep neural networks with embedded invariance](https://doi.org/10.1017/jfm.2016.615) · *J. Fluid Mech. 2016* |
| Learned CFD<br>[![GitHub stars for google/jax-cfd](https://img.shields.io/github/stars/google/jax-cfd?style=flat-square&label=Stars)](https://github.com/google/jax-cfd) | [Machine learning–accelerated computational fluid dynamics](https://doi.org/10.1073/pnas.2101784118) · *PNAS 2021* |
| Solver-in-the-Loop<br>[![GitHub stars for tum-pbs/Solver-in-the-Loop](https://img.shields.io/github/stars/tum-pbs/Solver-in-the-Loop?style=flat-square&label=Stars)](https://github.com/tum-pbs/Solver-in-the-Loop) | [Solver-in-the-Loop: Learning from Differentiable Physics to Interact with Iterative PDE-Solvers](https://proceedings.neurips.cc/paper/2020/hash/43e4e6a6f341e00671e123714de019a8-Abstract.html) · *NeurIPS 2020* |

#### Multiscale time stepping and rollouts

| Method | Paper and venue |
| :--- | :--- |
| HiTS<br>[![GitHub stars for luckystarufo/multiscale_HiTS](https://img.shields.io/github/stars/luckystarufo/multiscale_HiTS?style=flat-square&label=Stars)](https://github.com/luckystarufo/multiscale_HiTS) | [Hierarchical deep learning of multiscale differential equation time-steppers](https://doi.org/10.1098/rsta.2021.0200) · *Phil. Trans. R. Soc. A 2022* |
| MultiPDENet | [MultiPDENet: PDE-embedded Learning with Multi-time-stepping for Accelerated Flow Simulation](https://proceedings.mlr.press/v267/wang25bz.html) · *ICML 2025* |
| PDE-Refiner<br>[![GitHub stars for pdearena/pdearena](https://img.shields.io/github/stars/pdearena/pdearena?style=flat-square&label=Stars)](https://github.com/pdearena/pdearena) | [PDE-Refiner: Achieving Accurate Long Rollouts with Neural PDE Solvers](https://proceedings.neurips.cc/paper_files/paper/2023/hash/d529b943af3dba734f8a7d49efcb6d09-Abstract-Conference.html) · *NeurIPS 2023* |

### Scientific foundation models

#### Pretraining and transfer across PDEs

| Method | Paper and venue |
| :--- | :--- |
| Poseidon<br>[![GitHub stars for camlab-ethz/poseidon](https://img.shields.io/github/stars/camlab-ethz/poseidon?style=flat-square&label=Stars)](https://github.com/camlab-ethz/poseidon) | [Poseidon: Efficient Foundation Models for PDEs](https://proceedings.neurips.cc/paper_files/paper/2024/hash/84e1b1ec17bb11c57234e96433022a9a-Abstract-Conference.html) · *NeurIPS 2024* |
| MPP<br>[![GitHub stars for PolymathicAI/multiple_physics_pretraining](https://img.shields.io/github/stars/PolymathicAI/multiple_physics_pretraining?style=flat-square&label=Stars)](https://github.com/PolymathicAI/multiple_physics_pretraining) | [Multiple Physics Pretraining for Spatiotemporal Surrogate Models](https://proceedings.neurips.cc/paper_files/paper/2024/hash/d7cb9db5ade2db7814fbd01ee59f4c7b-Abstract-Conference.html) · *NeurIPS 2024* |
| DPOT<br>[![GitHub stars for HaoZhongkai/DPOT](https://img.shields.io/github/stars/HaoZhongkai/DPOT?style=flat-square&label=Stars)](https://github.com/HaoZhongkai/DPOT) | [DPOT: Auto-Regressive Denoising Operator Transformer for Large-Scale PDE Pre-Training](https://proceedings.mlr.press/v235/hao24d.html) · *ICML 2024* |
| PDE-Transformer<br>[![GitHub stars for tum-pbs/pde-transformer](https://img.shields.io/github/stars/tum-pbs/pde-transformer?style=flat-square&label=Stars)](https://github.com/tum-pbs/pde-transformer) | [PDE-Transformer: Efficient and Versatile Transformers for Physics Simulations](https://proceedings.mlr.press/v267/holzschuh25a.html) · *ICML 2025* |

#### In-context learning and ODE inference

| Method | Paper and venue |
| :--- | :--- |
| ICON<br>[![GitHub stars for LiuYangMage/in-context-operator-networks](https://img.shields.io/github/stars/LiuYangMage/in-context-operator-networks?style=flat-square&label=Stars)](https://github.com/LiuYangMage/in-context-operator-networks) | [In-context operator learning with data prompts for differential equation problems](https://doi.org/10.1073/pnas.2310142120) · *PNAS 2023* |
| FIM-ODE<br>[![GitHub stars for FIM4Science/OpenFIM](https://img.shields.io/github/stars/FIM4Science/OpenFIM?style=flat-square&label=Stars)](https://github.com/FIM4Science/OpenFIM) | [Foundation Inference Models for Ordinary Differential Equations](https://proceedings.mlr.press/v306/hubers26a.html) · *ICML 2026* |

### Inverse problems and generative models

#### Field reconstruction and data assimilation

| Method | Paper and venue |
| :--- | :--- |
| Hidden fluid mechanics<br>[![GitHub stars for maziarraissi/HFM](https://img.shields.io/github/stars/maziarraissi/HFM?style=flat-square&label=Stars)](https://github.com/maziarraissi/HFM) | [Hidden fluid mechanics: Learning velocity and pressure fields from flow visualizations](https://doi.org/10.1126/science.aaw4741) · *Science 2020* |
| DeepM&Mnet | [DeepM&Mnet: Inferring the electroconvection multiphysics fields based on operator approximation by neural networks](https://doi.org/10.1016/j.jcp.2021.110296) · *JCP 2021* |
| Inverse GNN<br>[![GitHub stars for computational-imaging/GraphPDE](https://img.shields.io/github/stars/computational-imaging/GraphPDE?style=flat-square&label=Stars)](https://github.com/computational-imaging/GraphPDE) | [Learning to Solve PDE-constrained Inverse Problems with Graph Networks](https://proceedings.mlr.press/v162/zhao22d.html) · *ICML 2022* |
| Variational assimilation<br>[![GitHub stars for googleinterns/invobs-data-assimilation](https://img.shields.io/github/stars/googleinterns/invobs-data-assimilation?style=flat-square&label=Stars)](https://github.com/googleinterns/invobs-data-assimilation) | [Variational Data Assimilation with a Learned Inverse Observation Operator](https://proceedings.mlr.press/v139/frerix21a.html) · *ICML 2021* |
| DAISI<br>[![GitHub stars for Erik-Wikingsson/DAISI](https://img.shields.io/github/stars/Erik-Wikingsson/DAISI?style=flat-square&label=Stars)](https://github.com/Erik-Wikingsson/DAISI) | [DAISI: Data Assimilation with Inverse Sampling using Stochastic Interpolants](https://proceedings.mlr.press/v306/andrae26a.html) · *ICML 2026* |

#### Conditional generation and posterior inference

| Method | Paper and venue |
| :--- | :--- |
| DiffusionPDE<br>[![GitHub stars for generativepde/DiffusionPDE](https://img.shields.io/github/stars/generativepde/DiffusionPDE?style=flat-square&label=Stars)](https://github.com/generativepde/DiffusionPDE) | [DiffusionPDE: Generative PDE-Solving under Partial Observation](https://proceedings.neurips.cc/paper_files/paper/2024/hash/eb3878c1dcbfff9ee95d5d033e5f5942-Abstract-Conference.html) · *NeurIPS 2024* |
| FNOPE<br>[![GitHub stars for mackelab/fnope](https://img.shields.io/github/stars/mackelab/fnope?style=flat-square&label=Stars)](https://github.com/mackelab/fnope) | [FNOPE: Simulation-based inference on function spaces with Fourier Neural Operators](https://proceedings.neurips.cc/paper_files/paper/2025/hash/57e5c3cb4c1e56cd7c12569426121a31-Abstract-Conference.html) · *NeurIPS 2025* |

### Theory and analysis

#### Approximation and complexity

| Method | Paper and venue |
| :--- | :--- |
| Elliptic approximation | [Parametric Complexity Bounds for Approximating PDEs with Neural Networks](https://proceedings.neurips.cc/paper_files/paper/2021/hash/7edccc661418aeb5761dbcdc06ad490c-Abstract.html) · *NeurIPS 2021* |
| Approximation bounds | [Generic bounds on the approximation error for physics-informed (and) operator learning](https://proceedings.neurips.cc/paper_files/paper/2022/hash/46f0114c06524debc60ef2a72769f7a9-Abstract-Conference.html) · *NeurIPS 2022* |

#### Convergence and generalization

| Method | Paper and venue |
| :--- | :--- |
| PINN convergence | [On the Convergence of Physics Informed Neural Networks for Linear Second-Order Elliptic and Parabolic Type PDEs](https://doi.org/10.4208/cicp.OA-2020-0193) · *Commun. Comput. Phys. 2020* |
| Deep Ritz analysis | [A Priori Generalization Analysis of the Deep Ritz Method for Solving High Dimensional Elliptic Partial Differential Equations](https://proceedings.mlr.press/v134/lu21a.html) · *COLT 2021* |

## Libraries

| Library | Typical use |
| :--- | :--- |
| [DeepXDE](https://github.com/lululxvi/deepxde)<br>[![GitHub stars for lululxvi/deepxde](https://img.shields.io/github/stars/lululxvi/deepxde?style=flat-square&label=Stars)](https://github.com/lululxvi/deepxde) | Solve forward and inverse problems with PINNs and DeepONets. |
| [NeuralOperator](https://github.com/neuraloperator/neuraloperator)<br>[![GitHub stars for neuraloperator/neuraloperator](https://img.shields.io/github/stars/neuraloperator/neuraloperator?style=flat-square&label=Stars)](https://github.com/neuraloperator/neuraloperator) | Train Fourier and geometry-informed neural operators in PyTorch. |
| [PDEArena](https://github.com/pdearena/pdearena)<br>[![GitHub stars for pdearena/pdearena](https://img.shields.io/github/stars/pdearena/pdearena?style=flat-square&label=Stars)](https://github.com/pdearena/pdearena) | Evaluate time-dependent PDE surrogates and rollout strategies. |
| [SolveTide](https://github.com/nazeeh111/SolveTide)<br>[![GitHub stars for nazeeh111/SolveTide](https://img.shields.io/github/stars/nazeeh111/SolveTide?style=flat-square&label=Stars)](https://github.com/nazeeh111/SolveTide) | Inspect gradients in CPU examples for heat conduction and elasticity. |
| [torchdiffeq](https://github.com/rtqichen/torchdiffeq)<br>[![GitHub stars for rtqichen/torchdiffeq](https://img.shields.io/github/stars/rtqichen/torchdiffeq?style=flat-square&label=Stars)](https://github.com/rtqichen/torchdiffeq) | Differentiate through ODE solutions in PyTorch. |
| [torchdyn](https://github.com/DiffEqML/torchdyn)<br>[![GitHub stars for DiffEqML/torchdyn](https://img.shields.io/github/stars/DiffEqML/torchdyn?style=flat-square&label=Stars)](https://github.com/DiffEqML/torchdyn) | Build continuous-depth models and neural differential equations. |
| [PySINDy](https://github.com/dynamicslab/pysindy)<br>[![GitHub stars for dynamicslab/pysindy](https://img.shields.io/github/stars/dynamicslab/pysindy?style=flat-square&label=Stars)](https://github.com/dynamicslab/pysindy) | Fit sparse dynamical systems and inspect candidate equation terms. |

## Contributing

Suggest a paper with its primary publication link, code if available, and a sentence explaining what it adds. For benchmarks, include data access, splits, metrics and a known limitation.

Each topic lists at most 15 papers. We aim for at least 80% of entries from leading conferences and journals, with at most 20% preprints.

The maintainer authored or coauthored the papers on dimensionless learning, UNIDE and C-HiDeNN-TD.

Contact [Xiaoyu Xie](mailto:xiaoyuxie2020@u.northwestern.edu).

## License

The maintainer’s original contributions to this guide are available under the [MIT + NO CLAUDE License (MITNC-1.0)](LICENSE). Section 2 excludes Anthropic and related parties. Linked papers, code and datasets retain their own licenses.
