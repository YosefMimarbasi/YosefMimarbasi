
# <img src="./text/title.svg" height="48" alt="hello, im yosef!" />

ece @ cornell / bridges scholar / interested in the software-hardware intersection

<img src="./text/portfolio.svg" height="24" align="middle" alt="Portfolio" /> <a href="https://yosef.click"><picture><source media="(prefers-color-scheme: dark)" srcset="./link-dark.svg" /><img src="./link-light.svg" width="14" alt="link" /></picture></a> · <img src="./text/github.svg" height="24" align="middle" alt="GitHub" /> <a href="https://github.com/YosefMimarbasi"><picture><source media="(prefers-color-scheme: dark)" srcset="./link-dark.svg" /><img src="./link-light.svg" width="14" alt="link" /></picture></a> · <img src="./text/linkedin.svg" height="24" align="middle" alt="LinkedIn" /> <a href="https://linkedin.com/in/yosef-mimarbasi"><picture><source media="(prefers-color-scheme: dark)" srcset="./link-dark.svg" /><img src="./link-light.svg" width="14" alt="link" /></picture></a> · <img src="./text/email.svg" height="24" align="middle" alt="Email" /> <a href="mailto:ym583@cornell.edu"><picture><source media="(prefers-color-scheme: dark)" srcset="./link-dark.svg" /><img src="./link-light.svg" width="14" alt="link" /></picture></a>

## <img src="./text/built.svg" height="36" alt="Things I've built" />

- <img src="./text/radar.svg" height="24" align="middle" alt="Handheld Radar Heartbeat Sensor" /> <a href="https://github.com/YosefMimarbasi/heartbeat-scanner"><picture><source media="(prefers-color-scheme: dark)" srcset="./link-dark.svg" /><img src="./link-light.svg" width="14" alt="link" /></picture></a> - Built a handheld 24 GHz radar system that tracks up to 3 people by range and bearing on an ESP32-S3. Integrated two radar sensors through UART and I2C, wrote resynchronizing binary frame parsers in C, and verified reliability with 13,000+ unit-test checks and 5,000 fuzzed input frames. (<img src="./text/demo.svg" height="24" align="middle" alt="virtual demo" /> <a href="https://yosef.click/heartbeat-demo/"><picture><source media="(prefers-color-scheme: dark)" srcset="./link-dark.svg" /><img src="./link-light.svg" width="14" alt="link" /></picture></a>) *C · ESP32-S3 · UART · I2C · LVGL*

- <img src="./text/yos.svg" height="24" align="middle" alt="yOS: Real-Time Operating System" /> <a href="https://github.com/YosefMimarbasi/yOS"><picture><source media="(prefers-color-scheme: dark)" srcset="./link-dark.svg" /><img src="./link-light.svg" width="14" alt="link" /></picture></a> - Built a preemptive real-time operating system for the Raspberry Pi Pico. Implemented SysTick interrupts, SVC system calls, PendSV context switching, Rate Monotonic and round-robin scheduling, software-managed virtual memory, a custom heap allocator, and an interrupt-driven UART shell. *C · ARM Assembly · RP2040*

- <img src="./text/remind.svg" height="24" align="middle" alt="REMind: Alarm Avoiding REM Wake-Ups" /> - Built a sleep tracker that reads smartwatch heart-rate data and classifies sleep stages in real time on an FPU-less 48 MHz Cortex-M0+. Developed a fixed-point classifier and interrupt-driven UART communication over an HM-10 BLE bridge, achieving 80 ms data latency. *C · NXP FRDM-KL46Z · BLE · UART*

- <img src="./text/alpha.svg" height="24" align="middle" alt="Alpha Accelerator: FPGA Trading Pipeline" /> - Built an FPGA-based algorithmic trading system that parses live market data, evaluates price signals, and issues buy orders entirely in hardware. Designed a fixed-latency, fully pipelined Verilog architecture targeting sub-microsecond tick-to-trade execution, bypassing the host CPU entirely. *Verilog · Cyclone V · FPGA · Quartus Prime*

- <img src="./text/spectre.svg" height="24" align="middle" alt="spectre" /> <a href="https://github.com/cx18121/spectre"><picture><source media="(prefers-color-scheme: dark)" srcset="./link-dark.svg" /><img src="./link-light.svg" width="14" alt="link" /></picture></a> - Built a live multiplayer fighting game that turns physical movement into gameplay using just a phone camera. Used real-time pose estimation to translate punches and movement into a 1v1 fighting game, with a Python game server, live multiplayer networking, and a shared spectator interface. *Python · FastAPI · MediaPipe · React · PixiJS · WebSockets · Claude API*

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./flower.png" />
    <img src="./flower-light.png" width="600" alt="a burgundy flower made of glowing powder, petals scattering at the edges" />
  </picture>
</p>

<hr />

<p align="center">
  <i>Feel free to reach out for projects, internships/co-ops, or just to say hello.</i>
</p>
