<h1 align="center">
  <img src="https://openisac-edge.github.io/assets/images/mark.svg" width="36" alt=""> OpenISAC Edge
</h1>

<p align="center">
  <strong>Integrated sensing and communication (ISAC) on 5G networks</strong><br>
  <a href="https://luna-xue.github.io/pages/team/">WINGS Lab</a> · University of Hawaiʻi at Mānoa
</p>

<p align="center">
  <a href="https://openisac-edge.github.io/">Website</a> ·
  <a href="https://github.com/OpenISAC-Edge/OpenISAC-Edge">Source code</a> ·
  <a href="https://openisac-edge.github.io/products/csi/#emulation">Demos</a> ·
  <a href="mailto:xxue@hawaii.edu?subject=OpenISAC%20demo%20request">Request a demo</a>
</p>

When someone walks past a wireless device, their movement changes how radio waves reach the base station. **OpenISAC Edge** is an open-source research platform for studying those changes using the same 5G uplink signals that carry data.

Record channel state information (CSI) from a running network, then replay it offline. Two labs can use the same recording to compare sensing algorithms without recreating the original motion.

## From a 5G uplink to a sensing experiment

1. **Capture with [OpenISAC-Edge](https://openisac-edge.github.io/products/edge/).** Our OCUDU fork streams CSI and equalized symbols from a 5G base station. It reports CSI for each allocated uplink subcarrier, receive port, and transmit layer.
2. **Inspect with [OpenISAC-CSI](https://openisac-edge.github.io/products/csi/).** On Linux or Windows, [view the live stream](https://openisac-edge.github.io/products/csi/#live), record a session, and [replay it offline](https://openisac-edge.github.io/products/csi/#offline) to examine Doppler shifts.
3. **Analyze the recording.** Export CSI from the app for analysis in Python, or use the [capture and analysis guide](https://github.com/OpenISAC-Edge/OpenISAC-Edge/tree/isac_branch/utils/isac) to record raw packets, reconstruct CSI grids, and work with GNU Radio.

## What motion looks like at 28 GHz

In these two experiments, OpenISAC-Edge emulates different Doppler shifts on a 28 GHz uplink. Compare the bright bands in the lower-left plots. Select an image to play the recording.

| Constant shift · +2 Hz | Back-and-forth motion · ±5 Hz |
| :---: | :---: |
| [![Spectrogram with a vertical band at +2 Hz](https://openisac-edge.github.io/assets/demos/posters/n257-constant-2hz.webp)](https://openisac-edge.github.io/assets/demos/n257-constant-2hz.webp) | [![Spectrogram with a band oscillating between −5 Hz and +5 Hz](https://openisac-edge.github.io/assets/demos/posters/n257-sinusoidal-5hz.webp)](https://openisac-edge.github.io/assets/demos/n257-sinusoidal-5hz.webp) |
| The band stays at one frequency. | The band crosses zero as the motion reverses. |

[Watch the three Doppler demos](https://openisac-edge.github.io/products/csi/#emulation) or [explore the channel emulator](https://openisac-edge.github.io/products/edge/#emulation).

## Research and collaboration

Our O-RAN and 6G research explores how a network can adapt its use of radio resources as sensing and data traffic compete for capacity. We also study which sensing models can run on edge devices within their memory, power, and latency budgets.

We welcome contributions of sensing algorithms, hardware integrations, and reproducible experiments. [Open an issue](https://github.com/OpenISAC-Edge/OpenISAC-Edge/issues) to report a bug or request a feature. To propose a collaboration, email [xxue@hawaii.edu](mailto:xxue@hawaii.edu?subject=Contributing%20to%20OpenISAC) with your hardware setup and the experiment you have in mind.

## Founding team

| Name | Project role | University of Hawaiʻi at Mānoa |
| --- | --- | --- |
| [Xiaochan Xue, Ph.D.](https://luna-xue.github.io/) | Founder | Assistant Professor |
| [Haoyue Tang, Ph.D.](https://loveisbasa.github.io/thy.github.io/index.html) | Founder | Assistant Professor |
| [Yao Zheng, Ph.D.](https://ece.hawaii.edu/faculty/profile?usr=88) | Co-founder | Associate Professor |
| [Boris Murmann, Ph.D.](https://ee.hawaii.edu/faculty/profile?usr=121) | Co-founder | Professor |
