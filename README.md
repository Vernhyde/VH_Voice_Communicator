# VH_Voice_Communicator
Cross-platform offline TTS communicator (Desktop, Mobile, and USB-C UAC1 hardware target) powered by local ONNX voice models.

## Layout
  - `training/` — Dataset prep, prompt corpus, and Piper ONNX export scripts
  - `app/` — Shared Desktop and Mobile TTS client
  - `hardware/` — SBC USB-C UAC1 microphone gadget scripts and protocol specs
  - `voices/` — Local voice pack directory (models ignored by Git)
