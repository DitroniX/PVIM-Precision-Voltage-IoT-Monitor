# PVIM ESP32 AD7606 Precision Voltage IoT Monitor SDK Board

<!-- ditronix-project-overview -->
PVIM is an eight-channel synchronous data-acquisition project for simultaneously sampled voltage and current-monitoring applications.
<!-- /ditronix-project-overview -->

<!-- ditronix-guide-links -->
## Find a guide

[Project overview](https://docs.ditronix.net/projects/pvim/) · [Code docs](https://docs.ditronix.net/code/PVIM-Precision-Voltage-IoT-Monitor/) · [Schematics](https://docs.ditronix.net/projects/pvim/Schematic-Diagrams) · [Board updates](https://docs.ditronix.net/projects/pvim/Updates) · [Discussions](https://github.com/DitroniX/PVIM-Precision-Voltage-IoT-Monitor/discussions)
<!-- /ditronix-guide-links -->

<!-- ditronix-project-at-a-glance -->
## Board at a glance

| What it offers | Details |
| --- | --- |
| Acquisition | Eight simultaneously sampled channels with isolated inputs. |
| Conversion | Documented 16-bit ADC data-acquisition platform. |
| Controller | Original ESP32-based design. |
| Applications | Voltage measurements and suitable current-sensor or shunt arrangements. |
| Development | Proposed processor and connectivity upgrades are separate from the original board. |
<!-- /ditronix-project-at-a-glance -->

UPDATE: 20th April 2026.  This evaluation board is in redesign.



This PVIM Board is a Precision, Eight Channel, Synchronous Data Acquisition board with Simultaneously Sampled Isolated Inputs.

This project is planned to be updated and launched on **KickStarter in Q2 2025**.  Other information can be found on [Hackster.io](https://www.hackster.io/DitroniX/pvim-esp32-ad7606-precision-voltage-iot-monitor-sdk-board-acbe1f) 

Updates include:

* Increased speed of MCU, such as ESP32-S3 or better ESP32-P4. This will provide better computational speed where high speed data acquisitions are needed.

* Change the USB to the Type C and also update the UART due to obsolescence.

* Tinker with the PSU. Whilst it is OK I want to improve.

* Add Ethernet. This would help in many use cases.

The AD7606BBSTZ (16-bit ADC with 800 kSPS), or even an AD7606C-18BSTZ (18-bit ADC with 1 MSPS on all channels), is still in the shopping list.

PVIM Beta PCB
![PVIM Beta](https://github.com/DitroniX/PVIM-Precision-Voltage-IoT-Monitor/blob/main/Datasheets%20and%20Information/PVIM%20ESP32%20AD7606%20SDK%201.2304.101%20Beta%20-%20%20Base%20Board.jpg?raw=true)

![PVIM Beta](https://github.com/DitroniX/PVIM-Precision-Voltage-IoT-Monitor/blob/main/Datasheets%20and%20Information/PVIM%20ESP32%20AD7606%20SDK%201.2304.101%20Beta%20-%20%20U.FL%20Pigtails%20SMA.jpg?raw=true)

PVIM Beta PCB Input Options and filtering
![PVIM Beta](https://github.com/DitroniX/PVIM-Precision-Voltage-IoT-Monitor/blob/main/Datasheets%20and%20Information/PVIM%20ESP32%20AD7606%20SDK%201.2304.101%20Beta%20-%20Mixed%20Input%20Connectors%20Filter%20RC.jpg?raw=true)

![PVIM Beta](https://github.com/DitroniX/PVIM-Precision-Voltage-IoT-Monitor/blob/main/Datasheets%20and%20Information/PVIM%20ESP32%20AD7606%20SDK%201.2304.101%20Beta%20-%20Mixed%20Input%20Connectors%20Full.jpg?raw=true)

------------

 The **PVIM ESP32 AD7606 Precision Voltage IoT Monitor** board main requirements:
 
- Accurately Measure Voltages, from a Positive and Negative Range
- Low Noise
- Good Dynamic Voltage Range
- Self-Contained Board for IoT Projects
- Minimum of Eight Totally Separate Inputs – Each Configurable
- Wide DC Input Power Voltages.  Board must be able to be Powered from around 12V to 48V Directly
- Ability to Monitor Lead-Acid, Lithium Batteries. 48V Strings, or Individuals
- Ability to Facilitate Current Monitoring via CT Clamps or DC Shunts 
- High Impedance Inputs
- Ability to Provide Sensitive Voltage Measurements
- Ability to Provide Temperature measurements
- Ability to Store Parameters and Log Measurements to EEPROM
- Minimal Calibration Requirements
- Compact but Flexible 
- Lower Current Usage
- Controlled using an ESP32 MCU
- Easy USB Connectivity Flashing, Logging etc

------------

 The **PVIM ESP32 AD7606 Precision Voltage IoT Monitor** board specification overview:
 
- ESP32 MCU with integrated Wi-Fi and Bluetooth connectivity 
- AD7606BSTZ 8 Channel DAS DSP
- Digital Volt Meter (DVM)
- 8 x Simultaneously Sampled Isolated Inputs
- Synchronous Data Acquisition
- 16-bit ADC with 200 kSPS on All channels
- Oversampling Capability With Digital Filter
- True Bipolar Analog Inputs +/- 5 V | +/- 10 V
- Flexible Resistor Capacitor Networks on All Inputs
- Individual Inputs Can Be Balanced (Differential) or Unbalanced (Grounded)
- Second-order Antialiasing Analog Filter
- 7 kV ESD Rating On All Analog Input Channels
- 95.5 dB SNR, -107 dB THD
- 0.5 LSB INL,  0.5 LSB DNL
- Voltage Reference Internal (AD7606) or External (2.5V Reference On-board)
- Board Wide DC Power Input Range 8 to 60V
- USB Wemos D1 Compatible


## **Purchase**

Check the DitroniX website for PVIM boards, kit options and compatible accessories. Check the eBay store for current listings.

<p align="center"><a href="https://ditronix.net/"><img src="https://raw.githubusercontent.com/DitroniX/DitroniX/main/Files/DitroniX%20Shop.png" alt="DitroniX Shop" width="49%"></a> <a href="https://www.ebay.co.uk/usr/ditronixuk"><img src="https://raw.githubusercontent.com/DitroniX/DitroniX/main/Files/eBay%20Shop.png" alt="DitroniX eBay Store" width="49%"></a></p>

## **KickStarter**

This project is planned to be updated and launched on [KickStarter](https://www.kickstarter.com/profile/ditronix/created) in Q2 2025.

## Further information

| Project resources | Community and support |
| --- | --- |
| [Code examples](Code/) for firmware and sketches | [Discussions](https://github.com/DitroniX/PVIM-Precision-Voltage-IoT-Monitor/discussions) for questions and feedback |
| [Datasheets and information](Datasheets%20and%20Information/) for hardware documentation | [Issues](https://github.com/DitroniX/PVIM-Precision-Voltage-IoT-Monitor/issues) for bug reports and fixes |
| [Certification](Certification/) for project and component records | [Contact DitroniX](https://ditronix.net/contact/) |
| [Project wiki](https://github.com/DitroniX/PVIM-Precision-Voltage-IoT-Monitor/wiki) for setup and technical guidance | [Other DitroniX projects](https://github.com/DitroniX?tab=repositories) |

[Hackster](https://www.hackster.io/DitroniX) · [X / Twitter](https://twitter.com/DitroniX) · [LinkedIn](https://www.linkedin.com/in/g8puo/) · [Support the STEM projects](https://www.buymeacoffee.com/DitroniX)

**Dave Williams · Maidstone, UK**

Electronics engineer, software developer, R&D support, RF engineering, product certification and testing, and STEM ambassador.

## STEM

**Supporting [STEM Learning](https://www.stem.org.uk/)**

Life is one long exciting learning curve, help others by setting the seed to knowledge.

<p align="center"><a href="https://www.stem.org.uk/"><img src="https://raw.githubusercontent.com/DitroniX/DitroniX/main/Files/STEM%20Learning.png" alt="DitroniX supporting STEM Learning" width="49%"></a> <img src="https://raw.githubusercontent.com/DitroniX/DitroniX/main/Files/STEM%20Ambassadors%20Volunteer.png" alt="STEM Ambassadors Volunteer" width="49%"></p>
