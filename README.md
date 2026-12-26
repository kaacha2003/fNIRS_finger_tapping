# fNIRS preprocessing: finger tapping

Does oxygenated hemoglobin rise over the motor cortex when people tap their fingers? This notebook cleans raw fNIRS recordings from 5 participants and compares tapping with rest.

## Steps

1. Load the raw light signal
2. Check signal quality (scalp coupling index)
3. Correct motion (TDDR)
4. Convert to hemoglobin (modified Beer-Lambert law)
5. Bandpass filter, 0.05 to 0.7 Hz
6. Average trials and extract one feature per participant

## Run it

You need Python and git.

    pip install -r requirements.txt
    jupyter notebook fnirs_preprocessing.ipynb

Choose **Run All**. The first run downloads the data (about 90 MB).

## Limits

Five participants, so results are descriptive only. The size of the effect in µM depends on the assumed path-length setting (6.0). Short channels are removed, not used to correct for scalp blood flow.

## Credit

- Data: Robert Luke, [BIDS-NIRS-Tapping](https://github.com/rob-luke/BIDS-NIRS-Tapping)
- Software: [MNE-Python](https://mne.tools) and [MNE-NIRS](https://mne.tools/mne-nirs/)
- Starter code was written with Claude (AI). Interpretation is my own, edited with Claude's help.
