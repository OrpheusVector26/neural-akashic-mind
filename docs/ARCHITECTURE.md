Flow: EEG -> LSL -> MNE preprocessing -> Braindecode/snnTorch decoding -> NIR export -> neuromorphic (Loihi/Lava) OR simulation -> Memorose L0-L3 -> Akashik Field sync
Options: A simulation-only (Brian2/Nengo), B PyTorch SNN (snnTorch/SpikingJelly), C hardware path (Loihi, authorization required)
Limitations: no live human data without IRB/ethics; performance numbers cited, not invented.
