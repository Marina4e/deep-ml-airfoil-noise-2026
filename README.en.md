# Deep ML — Airfoil Noise Prediction

[Українська](README.md) · **English**

A regression project built with Python and PyTorch. The models predict scaled sound pressure level in decibels (dB) from frequency and experimental conditions. Performance is evaluated on held-out configurations.

The [Airfoil Self-Noise dataset](https://archive.ics.uci.edu/dataset/291/airfoil+self-noise) contains 1,503 NASA wind tunnel measurements. The models use five features: frequency, angle of attack, chord length, free-stream velocity, and suction-side boundary layer displacement thickness.

The dataset was created by Thomas Brooks, D. Pope, and Michael Marcolini. [DOI 10.24432/C5VW2C](https://doi.org/10.24432/C5VW2C). The data is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

## Project results

Of the four models, the multilayer perceptron with ReLU achieved the lowest error on held-out configurations. Its MAE was **1.97 dB**, its RMSE was **2.61 dB**, and its R² was **0.855**. The network with the same architecture and no ReLU had an MAE of **3.94 dB**. These results come from one split by configuration.

- The [main notebook](Airfoil_Noise_Regression.ipynb) covers data checks, splitting by configuration, training data exploration, model training, plots, and evaluation with MAE, RMSE, and R².
- The [worked analysis](Airfoil_Noise_Worked_Analysis.ipynb) includes data checks, the noise spectrum for one configuration, and a step-by-step calculation of MAE and MSE for three measurements.
- The [HTML report and Lesson 0](docs/index.html) introduce machine learning through this project, compare the models, and link to five separate HTML lessons. Open the file in a browser.

## Five studies

| Study | Completed analysis |
| --- | --- |
| [1. Data checks](Airfoil_Noise_Worked_Analysis.ipynb) | Checked the records and velocity range, plotted the spectrum for one configuration, and calculated MAE and MSE by hand. |
| [2. Frequency and airflow](Airfoil_02_Frequency_and_Flow.ipynb) | Plotted the training data and compared spectra at different airflow speeds while holding chord length and angle of attack fixed. |
| [3. Linear regression and gradient descent](Airfoil_03_Linear_Regression.ipynb) | Verified a gradient and weight update, then compared three SGD learning rates with the training-mean baseline. |
| [4. The effect of ReLU](Airfoil_04_ReLU_Ablation.ipynb) | Compared two networks with the same architecture using learning curves, validation error, and the shape of the predicted spectrum. |
| [5. Errors on held-out configurations](Airfoil_05_Held_Out_Error.ipynb) | Compared test metrics, identified frequency bands and configurations with the largest errors, and estimated the MAE difference by bootstrapping configurations. |

The notebooks contain executed cells and saved outputs. The explanations, plot labels, and report are in English.

Read the HTML lessons in order. [0. Introduction](docs/index.html) · [1. Data and errors](docs/lesson-1.html) · [2. Frequency and airflow](docs/lesson-2.html) · [3. Linear model](docs/lesson-3.html) · [4. The effect of ReLU](docs/lesson-4.html) · [5. Test results](docs/lesson-5.html)

## Open the project in Visual Studio Code

### Browse the files

1. Sign in to GitHub as `Marina4e`. The repository is private.
2. Open the [repository](https://github.com/Marina4e/deep-ml-airfoil-noise) and select **Code → Download ZIP**.
3. Extract the ZIP. In VS Code, select **File → Open Folder** and open the folder containing `README.md`.
4. Open either README and press **Ctrl+Shift+V** to preview the formatted Markdown.

### Clone and pull updates

1. Make sure Git is installed. In VS Code, press **Ctrl+Shift+P** and select **Git: Clone**.
2. Paste `https://github.com/Marina4e/deep-ml-airfoil-noise.git`. If prompted, sign in to GitHub as `Marina4e`.
3. Choose a folder for the clone and select **Open**.
4. To pull changes from GitHub, open the Command Palette and select **Git: Pull**.

## Reproduce the results

1. Open the project folder in VS Code and install the **Python** and **Jupyter** extensions from Microsoft.
2. Install the dependencies in your Python environment. The CPU version of PyTorch is sufficient.

   ```powershell
   python -m pip install pandas matplotlib scikit-learn ipykernel
   python -m pip install torch --index-url https://download.pytorch.org/whl/cpu
   ```

3. Open a notebook, select **Select Kernel**, and choose the same Python environment. Select **Run All**. Each notebook can run independently from the project root.

The [original UCI data file](data/airfoil_self_noise.dat) is included in the project, so the notebooks can run offline once the dependencies are installed.
