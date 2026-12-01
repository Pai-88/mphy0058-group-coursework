# Heart Rate from an Optical Sensor and a Phone Camera

MPHY0058 Introduction to Programming in Biomedical Engineering, group coursework, **Group 27**

We estimate a person's heart rate in Python from two recordings of a finger:

1. **Optical sensor:** a 30 s signal of the light reflected from a finger

   ![Problem 1: the beats are found one by one, then the FFT peak gives the heart rate](figures/pulse_beats.gif)

2. **Phone camera:** a 62 s video of a finger on the lens

   ![Problem 2: the mean grayscale of each video frame, the beats found one by one, then the FFT peak](figures/pulse_beats_video.gif)

The full explanation is in [`report/report.pdf`](report/report.pdf).

## Results

| Recording | FFT | Counting beats | Reported |
|---|---|---|---|
| Problem 1: optical sensor | 55.6 bpm | 55.5 bpm (27 beats) | about 56 bpm |
| Problem 2: finger video | 71.5 bpm | 71.9 bpm (73 beats) | about 72 bpm |

In each problem the two methods are consistent. There was no reference measurement, such as an ECG, so this does not show how accurate they are.

## Method

- **Problem 1** removes the straight-line trend, applies a 0.5 to 5 Hz Butterworth band-pass filter, then uses both methods below.

  ![Steps of the Problem 1 method](figures/problem1_pipeline.png)

- **Problem 2** reduces each video frame to its mean grayscale value, removes the straight-line trend, then uses both methods below.

  ![Steps of the Problem 2 method](figures/problem2_pipeline.png)

- **FFT:** Hann window, zeros added, then the largest peak between 40 and 200 bpm.
- **Counting beats:** find the peaks and use the average time between them.

## Files

| Path | Contents |
|---|---|
| `heart_rate.ipynb` | All the code: Problem 1 (optical sensor), Problem 2 (finger video) and the OpenCV and scikit-image grayscale comparison |
| `requirements.txt` | Python packages needed to run the notebook |
| `data/` | Input data |
| `figures/` | Figures made by the notebook, and the two pipeline diagrams and two animations shown above |
| `report/` | Report PDF and its LaTeX source |

## How to run

1. Clone the repository.

   ```bash
   git clone https://github.com/Pai-88/mphy0058-group-coursework.git
   ```

2. Download `data.zip` from the module Moodle page and put **`video_of_finger.MOV`** in `data/`. It is 118 MB, which is over GitHub's 100 MB limit, so it is not in this repository. The sensor data, `heart_beat_signal.csv`, is already there.

3. Install the packages.

   ```bash
   pip install -r requirements.txt
   ```

4. Open `heart_rate.ipynb` from the top folder of the repository and choose **Run All**. Figures are saved to `figures/`.

Tested with Python 3.14, NumPy 2.5, SciPy 1.18, pandas 3.1, Matplotlib 3.11, OpenCV 5.1 and scikit-image 0.26.

## Group members

| Name | GitHub |
|---|---|
| Paing Hein Htet | [Pai-88](https://github.com/Pai-88) |
| Susanna Law | [susannalaw](https://github.com/susannalaw) |
| Sina Ahani | [prince-of-pars](https://github.com/prince-of-pars) |
| Soby Elankeeran | [Sobyyyy](https://github.com/Sobyyyy) |
| Sam Mueller Canonico | [sammuellercanonico](https://github.com/sammuellercanonico) |
| Jucheol Lee | [wawadddd](https://github.com/wawadddd) |
