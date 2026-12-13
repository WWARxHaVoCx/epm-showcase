# Endpoint Performance Manager

Endpoint Performance Manager (EPM) is a Windows desktop utility I built in Python. It brings session baselining, reversible power-plan changes, and driver update preparation into one interface.

[View the five-page EPM demo](EPM-Demo.pdf)

## What the demo shows

| Workflow | What EPM shows |
| --- | --- |
| System baseline | Capture the current power plan, CPU load, available memory, and free disk space. Compare readings at the before, applied, and restored stages. |
| Performance session | Choose a Windows power plan, capture preparation readings, and restore the previous plan when the session ends. |
| Driver review and backup | Compare installed and available driver versions, then export existing drivers before making a change. |
| Recovery rehearsal | Walk through a simulated driver update and recovery outcome with sample data. |

## What I built

- Designed the desktop workflow and interface using Python and CustomTkinter.
- Implemented session controls around Windows power plans and system measurements.
- Built driver review, backup, and recovery workflows around Windows Update and PnPUtil.

The screenshots use sample data. The recovery rehearsal shown in the PDF is a simulation.

**Built by Brayden McNeal** · [LinkedIn](https://www.linkedin.com/in/brayden-mcneal-773440361/)
