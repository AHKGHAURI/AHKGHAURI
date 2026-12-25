## Hi, I'm Ahmad Hassan

**Computer Engineering student at [NUST](https://nust.edu.pk) (SEECS), Islamabad, Pakistan.**
I like taking an idea from a lecture or a paper and turning it into something that runs — in software, on a microcontroller, or in digital hardware.

<a href="https://www.linkedin.com/in/ahmad-hassan-ghauri/"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-161B22?style=flat-square&logoColor=white"></a>
<img alt="NUST" src="https://img.shields.io/badge/NUST-Computer%20Engineering-161B22?style=flat-square">
<img alt="Location" src="https://img.shields.io/badge/Islamabad-NUST%20H--12-161B22?style=flat-square">

---

### What I'm working on

| Area | Where I am |
|---|---|
| **Digital Design, FPGA & Architecture** | Writing synchronous RTL in SystemVerilog / Verilog, exploring RISC-V architecture, and building quantized neural-network accelerators on Intel Cyclone V FPGAs (verified in Verilator, ModelSim, and on board). |
| **Embedded Systems & Edge AI** | Interfacing analog sensor front-ends (`LM358` / `LM393`) with the ESP32, INT8 neural-network quantization, and exploring TinyML on resource-constrained hardware. |
| **Machine Learning & Deep Learning** | Completed the *Machine Learning* (Stanford & DeepLearning.AI) and *Deep Learning* (DeepLearning.AI) Specializations; building neural networks and neuroevolution engines in PyTorch, TensorFlow, and C++17. |
| **Deep Reinforcement Learning** | Early exploration of DRL for 5G/6G wireless communications (Cell-Free Massive MIMO user association and adaptive resource allocation). |

### Toolbox

<table>
  <tr>
    <td><b>Languages</b></td>
    <td>
      <img alt="Python" src="https://img.shields.io/badge/Python-161B22?style=flat-square&logo=python&logoColor=white">
      <img alt="C++17" src="https://img.shields.io/badge/C++17-161B22?style=flat-square&logo=cplusplus&logoColor=white">
      <img alt="SystemVerilog" src="https://img.shields.io/badge/SystemVerilog-161B22?style=flat-square">
      <img alt="Verilog" src="https://img.shields.io/badge/Verilog-161B22?style=flat-square">
    </td>
  </tr>
  <tr>
    <td><b>AI / ML</b></td>
    <td>
      <img alt="PyTorch" src="https://img.shields.io/badge/PyTorch-161B22?style=flat-square&logo=pytorch&logoColor=white">
      <img alt="TensorFlow" src="https://img.shields.io/badge/TensorFlow-161B22?style=flat-square&logo=tensorflow&logoColor=white">
      <img alt="INT8 Quantization" src="https://img.shields.io/badge/INT8%20Quantization-161B22?style=flat-square">
      <img alt="Deep RL" src="https://img.shields.io/badge/Deep%20RL-learning-30363D?style=flat-square&labelColor=161B22">
      <img alt="TinyML" src="https://img.shields.io/badge/TinyML-learning-30363D?style=flat-square&labelColor=161B22">
    </td>
  </tr>
  <tr>
    <td><b>Hardware & Embedded</b></td>
    <td>
      <img alt="Cyclone V FPGA" src="https://img.shields.io/badge/Cyclone%20V%20FPGA-161B22?style=flat-square">
      <img alt="ESP32" src="https://img.shields.io/badge/ESP32-161B22?style=flat-square&logo=espressif&logoColor=white">
      <img alt="Digital Logic" src="https://img.shields.io/badge/Digital%20Logic-161B22?style=flat-square">
      <img alt="Analog Front-Ends" src="https://img.shields.io/badge/Analog%20Circuits-161B22?style=flat-square">
      <img alt="RISC-V" src="https://img.shields.io/badge/RISC--V-learning-30363D?style=flat-square&logo=riscv&logoColor=white&labelColor=161B22">
    </td>
  </tr>
  <tr>
    <td><b>EDA & Dev Tools</b></td>
    <td>
      <img alt="Quartus Prime" src="https://img.shields.io/badge/Quartus%20Prime-161B22?style=flat-square">
      <img alt="Vivado" src="https://img.shields.io/badge/Vivado-161B22?style=flat-square">
      <img alt="Verilator" src="https://img.shields.io/badge/Verilator-161B22?style=flat-square">
      <img alt="ModelSim" src="https://img.shields.io/badge/ModelSim-161B22?style=flat-square">
      <img alt="Proteus" src="https://img.shields.io/badge/Proteus-161B22?style=flat-square">
      <img alt="FastAPI" src="https://img.shields.io/badge/FastAPI-161B22?style=flat-square&logo=fastapi&logoColor=white">
      <img alt="Docker" src="https://img.shields.io/badge/Docker-161B22?style=flat-square&logo=docker&logoColor=white">
      <img alt="Git" src="https://img.shields.io/badge/Git-161B22?style=flat-square&logo=git&logoColor=white">
    </td>
  </tr>
</table>

<sub>Badges marked <b>learning</b> are areas I'm actively studying and exploring further.</sub>

### Projects

| Project | What it is | Stack |
|---|---|---|
| **8×8 INT8 Systolic-Array TPU** *(Private repo)* | Real-time neural-network accelerator in SystemVerilog for the **Terasic DE10-Standard** (Cyclone V `5CSXFC6D6F31C6`), built with [@haseeb6111](https://github.com/haseeb6111). PyTorch-trained MLP (`784→32→10`) quantized to INT8 and verified bit-exact on FPGA hardware at **90,909 images/s** (`448 cycles / 8.96 µs @ 50 MHz`, 99/100 test accuracy) with a live USB-Blaster JTAG digit-drawing & 4-step pipeline inspector. | SystemVerilog · PyTorch · INT8 · Quartus · Verilator |
| [**FieldSight**](https://github.com/AHKGHAURI/fieldsight) ([Live Demo](https://fieldsight-sigma.vercel.app)) | Satellite crop-health & irrigation advisor combining Sentinel-2 NDVI, Open-Meteo weather, FAO-56 soil-water balance, and Urdu voice output (Capital Youth Expo 2026, Track 4; 185 automated backend tests). | Python · FastAPI · React · Docker |
| [**Autonomous Traffic Neuroevolution**](https://github.com/AHKGHAURI/autonomous-traffic-neuroevolution) | Autonomous vehicles learning racetrack and 4-lane highway driving via a zero-dependency C++17 neural network + genetic algorithm engine, 7-ray LIDAR sensors, and a live Java Swing dashboard. | C++17 · Neuroevolution · OOP · Java Swing |
| [**24-Hour Digital Clock**](https://github.com/AHKGHAURI/digital-clock-cd4026) | HH:MM:SS clock built three ways: a CD4026 / NE555 circuit simulated in Proteus, physical hardware prototype, and a synchronous Verilog RTL re-implementation verified in ModelSim. | Verilog · Proteus · ModelSim |
| **Analog Environmental Monitor + ESP32 Logger** | Pure-analog NTC thermistor window-comparator alarm (`LM358` buffer, `LM393` hysteresis, `BC547` driver) paired with an ESP32 + 0.96" OLED digital temperature readout and PC telemetry logger (NUST EDC project). | Analog Circuits · ESP32 · C++ · Python |
| [**ICT Inventory Management System**](https://github.com/AHKGHAURI/ICT-Inventory-Management-System) | Desktop application for managing employees, suppliers, and products with a unified dashboard and live database stats. | Python · Tkinter · MySQL |

<!--
  GitHub stats cards — uncomment once there is more public commit history.

<img height="150" alt="GitHub stats" src="https://github-readme-stats.vercel.app/api?username=AHKGHAURI&show_icons=true&hide_border=true&theme=transparent&hide=stars">
<img height="150" alt="Top languages" src="https://github-readme-stats.vercel.app/api/top-langs/?username=AHKGHAURI&layout=compact&hide_border=true&theme=transparent">
-->

---

<sub>Open to engineering internships, research collaborations, and student projects in FPGA/RTL design, embedded AI, and machine learning — reach out on <a href="https://www.linkedin.com/in/ahmad-hassan-ghauri/">LinkedIn</a>.</sub>
