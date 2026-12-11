# 🧠 EEG Mind-Wandering Detection

Signal processing and deep learning pipelines for detecting **Mind Wandering (MW)** vs. **Focused Attention** states from multi-channel electroencephalography (EEG) recordings during live lectures and cognitive tasks.

---

## 📂 Repository Structure

| Notebook | Description |
| :--- | :--- |
| `main.ipynb` | Preprocessing and deep learning classification on the **Mind Wandering During Live Lectures** dataset (16-channel EEG sampled at 1024 Hz: `Fpz, Fp1, Fp2, F7, F8, F3, F4, T7, T8, C3, C4, P7, P8, O1, O2, Oz`). |
| `main_2.ipynb` | Extended experimental pipeline with spectral band-power extraction, artifact rejection, channel-wise normalization, and neural network training/evaluation. |
| `bcit_mw_NEMAR.ipynb` | Analysis and modeling on the **BCIT Mind Wandering (NEMAR / OpenNeuro)** dataset using MNE-Python and PyTorch. |
| `README.md` | Project documentation. |

---

## ⚙️ Methodology

1. **Signal Acquisition & Montages**:
   - Processes 16-channel 10–20 system EEG recordings (`fs = 1024 Hz`) and event trigger markers (`TriggerValues`, `TriggerTime`, `SampleTime`).
   - Applies zero-mean baseline correction and bandpass filtering across canonical EEG frequency bands ($\delta, 	heta, lpha, eta, \gamma$).
2. **Epoching & Feature Extraction**:
   - Segments continuous EEG streams around probe triggers into labeled trials.
   - Extracts time-domain and frequency-domain representations for classification.
3. **Deep Learning Classification**:
   - GPU-accelerated **PyTorch** models trained to discriminate mind-wandering episodes from on-task attention.

---

## 🚀 Getting Started

### Requirements
```bash
pip install torch numpy scipy mne scikit-learn matplotlib jupyter
```

### Usage
```bash
git clone https://github.com/sparsh0106/EEG-Mind-Wandering.git
cd EEG-Mind-Wandering
jupyter notebook
```
*(Update `data_dir` in the notebooks to point to your local `.npz` or NEMAR/BCIT dataset directory.)*

---

## License

This project is licensed under the [MIT License](LICENSE).

---

## 👤 Author

**Sparsh Agarwal** — [GitHub](https://github.com/sparsh0106) · [LinkedIn](https://www.linkedin.com/in/sparsh-agarwal-4b443b304/)
