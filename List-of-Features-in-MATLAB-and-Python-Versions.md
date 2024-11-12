| Feature           | MATLAB | Python |
| :---------------- | :----: | :----: |
| **Estimators**  |
| Pairwise Probing - Batch Process    |   Y      |   Y    |
| Pairwise Probing - Kalman Filter    |   Y      |   N    |
| Pairwise Probing - IEKF    |   Y      |   N    |
| Unpaired Probing (Borde-Traub method)    | Y | N |
| **Controllers**  |
| Electric Field Conjugation (EFC)    |   Y      |   Y    |
| EFC for normalized intensity   |   Y   |   Y   |
| Algorithmic Differentiation   |   N      |   Y*    |
| **Estimation and Control**  |
| Multi-star | Y | Y |
| Implicit EFC  | Y |  N |
| Dark Zone Maintenance | Y  | N |
| Fourier basis set | Y  | N |
| Self Coherent Camera (SCC) | Y  | N |
| Single Mode Fiber (SMF) EFC | Y  | N |
| **Deformable Mirrors**  | 
| DM actuator neighbor rule | Y  | N |
| Tied DM Actuators (100% crosstalk) | Y  | N |
| DM Crosstalk (0-100% crosstalk) | N  | N |
| **Optical Model**  |  
| Scalar Vortex | Y  | N |
| Central spot on vortex | Y  | N |
| Phase errors on vortex (full model only)  | Y  | N |
| Propagation through a single mode fiber | Y  | N |
| HLC occulter optimization (DM8 and DM9) | Y  | N |
| **Wrapper Capabilities** |
| Interfacing with PROPER full model | Y  | Y |
| Interfacing with CGISim full model | N  | N |
| **Other** |
| Parallel processing | Y  | N |
| Testbed compatibility | Y  | N |
| Per-iteration calculation of delta DM surface statistics | Y  | N |