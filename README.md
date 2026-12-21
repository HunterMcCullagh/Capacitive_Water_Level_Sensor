# Capacitive_Water_Level_Sensor
The purpose of this project is to create a circuit that measures water levels for applications such as hydroponics or maple syrup collection.

The sensor is comprised of 2 separate PCBs: the probe module and the base module.

Probe:
The probe is a PCB with traces that form an interdigitated capacitor where the capacitance and resistance of the circuit change with respect to the amount of the circuit submerged in water. Additionally to reuce costs, the PCB design consists of 4 probes connected to a single PCB with mousebites at the end of each probe for ease of removal.

<img width="409" height="839" alt="image" src="https://github.com/user-attachments/assets/7fb4ab94-e030-4d18-9059-341e886d6125" />

Base Module:
The base module utilizes a Wien Bridge Oscillator circuit to create a sine wave, which is passed through the Probe PCB. Afterwards, the output of the probe is put through a voltage divider and the peak of the amplitude is proprotional to the water level. See Spice Model  This can then be read through an ADC and digitized.

<img width="917" height="531" alt="3D_Picture" src="https://github.com/user-attachments/assets/3c23a9e8-1270-44ff-8191-4db335ca1b3d" />

See Base_Design_V2_Spice_Design.asc for further details of the circuit and how it performs with respect to the different water level cases.

<img width="1326" height="862" alt="image" src="https://github.com/user-attachments/assets/cb7e4861-c4ea-4e86-80c3-91d9075b9106" />
