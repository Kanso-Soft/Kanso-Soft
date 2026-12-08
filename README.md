# Kanso-Soft

I build Windows desktop tools in Rust and Tauri, with a focus on diagnosing input, processes, networking, and audio.

## Open source

| Project | What you can try |
| --- | --- |
| [OmniDesk](https://github.com/Kanso-Soft/OmniDesk) | Open a separate Win32 desktop, switch back, and see how the app manages its child processes. |
| [Input Diagnostics Pro](https://github.com/Kanso-Soft/Input-Diagnostics-Pro) | Check whether a keyboard or mouse is producing duplicate or unexpected events. |
| [ChessSNN](https://github.com/Kanso-Soft/ChessSNN) | Run an experimental chess engine with a spiking neural network and inspect position analysis. |

## Windows engineering projects

### Wavedrift

An audio player built around WASAPI, with a Rust playback engine and a Tauri interface. The engine handles audio handoff, DSP, and a separate video playback path. I worked on keeping playback responsive while the app updates library data and switches output devices.

### NetVanguard

A Windows firewall and network diagnostic tool. The backend applies Windows Filtering Platform rules, collects process and network events, and presents them by application in the desktop UI. The engineering challenge is keeping the event stream useful under load and giving long-running monitoring work a clear lifecycle.

### WinZen

A Windows system utility with an AI workspace that supports Gemini, OpenAI-compatible Chat Completions, and Anthropic-compatible Messages. The implementation separates credentials by endpoint, tests whether a model can return a usable response, and requests confirmation for supported system actions.

### Lutora

A display calibration project with ICC profile parsing and generation, per-monitor 16-bit gamma ramps, and an option to restore a saved ramp after an application changes it.
