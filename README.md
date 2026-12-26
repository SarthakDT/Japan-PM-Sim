# Japan PM Simulator

A desktop simulation game where you play Japan's Prime Minister: make policy decisions, manage approval ratings and react to random national events. The interface is built with Tkinter, and approval is charted over time with Matplotlib.

This is the original single-file version. A modular rewrite is in [Japan-PM-Sim-Modular](https://github.com/SarthakDT/Japan-PM-Sim-Modular).

## Features

- 47 prefectures, each with its own population and statistics
- Policies on the economy, unemployment, environment and welfare
- Random events such as scandals, disasters and booms
- Rival parties
- Save and load
- Approval graphs and an event log

## Run it

```bash
pip install matplotlib numpy
python simulator.py
```

Tkinter must be available (it ships with most Python installers).
