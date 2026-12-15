[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001669-blue)](https://doi.org/10.82901/nemar.nm001669)

# A magnetoencephalography dataset during three-dimensional reaching movements for brain-computer interfaces

Derivative MEG from all nine participants and two sessions each in the continuous tSSS-filtered portion of the three-dimensional reaching-movement collection.

All 18 continuous FIF recordings from Raw data.zip in item https://doi.org/10.6084/m9.figshare.22104839.v1 are included. The two sibling items containing 18 epoched MATLAB files each, with and without ICA, are omitted. The archive itself and its operating-system metadata are not redistributed. The collection is licensed CC-BY-4.0; the specific continuous-recording item is dedicated to CC0.

The label reaching3d denotes the paper’s right-arm center-out reaching task toward upper-left, upper-right, bottom-left, and bottom-right visual targets. Subject and session numbers retain the source Sub and ses entities. The header contains 306 MEG sensors plus auxiliary signals; channel tables preserve the actual stored channels. Acquisition sampling was reported as 600.615 Hz; each sidecar records the exact deposited header sampling rate. Spatiotemporal signal space separation was applied upstream, so this is a derivative. No additional signal filtering, ICA or resampling was applied in conversion. Signal arrays were rewritten to double-precision FIF with a zero-relative first sample and anonymous metadata.

Trigger values are preserved as onset events with zero duration. Their individual condition meanings are not assigned because a complete code-to-condition key was not verified. Participant names, acquisition dates and operator metadata are not retained.

Associated paper: https://doi.org/10.1038/s41597-023-02454-y.

Source: https://doi.org/10.6084/m9.figshare.c.6431021.v1. License: CC-BY-4.0.

Ethics approval quoted from the associated paper: “The experimental procedures were approved by the Institutional Review Board of the Seoul National University Hospital (approval number: 1105-095-363).”

The three auxiliary channels stored as EMG in the source FIF header are accelerometer signals according to the paper (channels 317–319); their types are corrected to MISC in both FIF headers and channel tables. Original channel names and voltage units are retained.
