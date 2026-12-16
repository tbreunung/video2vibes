# video2vibes &nbsp; [![Launch](https://img.shields.io/badge/Launch-C5050C?style=for-the-badge)](https://tbreunung.github.io/video2vibes/)

[ Dynamics, Structures, and Data Laboratory](https://dsdlab.engr.wisc.edu/) · University of Wisconsin–Madison

Measure vibration frequencies with your smartphone or webcam. Select a point on a moving object and watch its displacement and frequency spectrum update in real time.

<p align="center">
  <img src="video2vibes_screenshot.png" alt="video2vibes demonstration" width="85%">
</p>


## First measurement

1. Open the site in a browser (tested with Chrome and Safari so far).
2. Set the camera on a stable support. Place a small, contrasting mark on the moving object and illuminate it evenly.
3. Select **Start camera** and grant camera access. Drag a box around the mark, keeping the stationary background out of the box.
4. Select **Y** for vertical motion, **X** for horizontal motion, or **Auto** to use the axis with greater displacement variance.
5. Let the time window fill. Select **Pause** to inspect the peaks or **Export CSV** to save the current data. Resuming starts a new measurement.

The spring–mass demo runs without camera access. Its three prescribed frequencies are 2.40, 5.10 and 8.20 Hz. Try changing the time window and observe how the widths of the peaks change.

## Classroom experiment

Suspend a mass from a spring. Record several cycles after a small initial displacement. Repeat with a larger displacement, keeping the mass, spring, camera position and time window fixed. Does the measured frequency change by more than you can resolve? Compare your result with the prediction for a linear oscillator.

## How it works

- **Tracking.** Normalized cross-correlation locates the selected image patch in successive frames. A local quadratic fit estimates subpixel displacement.
- **Spectrum.** The app removes a linear trend, applies a Hann window and evaluates a Fourier sum at the measured frame timestamps. It interpolates local maxima and fits sine and cosine components sequentially to estimate peak amplitudes.
- **Readout.** The app reports up to three peaks. It requires at least two cycles in the current window and applies amplitude and noise thresholds. The dominant frequency describes the observed motion. Its interpretation as a natural frequency depends on the experiment.
- **CSV.** The first four columns contain elapsed time, horizontal and vertical displacement relative to the initial target, and detrended displacement along the selected axis. The last two contain frequency and spectral amplitude. The time and frequency columns are independent series of different lengths.

## Measurement limits

- At 30 frames per second the nominal Nyquist frequency is 15 Hz. Keep the motion well below this limit. Faster vibrations can appear at lower frequencies through aliasing.
- An 8-second record has a nominal frequency spacing of 0.125 Hz. The finer display grid and decimal places do not establish measurement accuracy.
- Displacement is in image pixels, with the longest image dimension capped at 960 pixels. Physical displacement requires calibration. Camera vibration, blur, lighting fluctuations and motion out of the image plane can affect the result.
- The simulated frequencies were recovered during development. A physical webcam trial was also reported. Accuracy across phone models and laboratory conditions has not been established.

## AI disclosure and attribution

Thomas Breunung developed video2vibes for teaching mechanical vibrations with assistance from **OpenAI Codex, an AI coding assistant based on GPT-6**. Codex generated the HTML, CSS and JavaScript, including the camera interface, motion tracker, spectral analysis, plots and CSV export. It also helped test the implementation with simulated signals and drafted this documentation. A more specific model build identifier was unavailable.

The application uses conventional image processing and signal analysis. It runs no AI model and calls no AI service. Camera frames and measurement data stay on the device. Students can export their own measurements locally.

## Source

The application is self-contained in `index.html`. It requires no build step, external libraries, API keys or application server. Serve it over HTTPS for camera access. No GitHub account is needed to use the public site.
