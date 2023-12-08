# Open Source Fluorescence Microscope
**This wiki explains how to build and automate an Open Source fluorescence microscope**

## Introduction

Originally, we built a fluorescence microscope to study the fluorescence of microalgae (_Chlamydomonas reinhardtii_, Ø 10 µm). The majority of the instrument was built using Thorlabs components and proprietary automated parts. Some other parts, such as the motorized sample stage and the focus motor were designed by us using 3D printing and automated with Arduino. We then evaluated the possibility to develop a fully Open instrument using in particular the OpenUC2 library and identified where we could design our own parts and where were the limitations to reducing the costs.

 <p align="center">
<a> <img src="https://github.com/Alienor134/CSL-forge/assets/20478886/9d6b3be7-2b43-4db4-b122-f7c39288a320" width="700"></a>
</p>

We fully automated the instrument (light sources, motors, camera) using Python libraries and integrate a database system. 
 <p align="center">
<a> <img src="https://github.com/Alienor134/CSL-forge/assets/20478886/14be693b-a48f-4551-9f14-b9fd3e34c8bc" width="550"></a>
</p>


The following sections will guide you through the building of the different parts. 

## Light sources

### Hardware

<div align="center">

| LED combination        | <img src="https://github.com/Alienor134/CSL-forge/assets/20478886/7aa49526-eede-44bf-8231-ce9d970ed84f" width=200> | [build details](https://github.com/SonyCSLParis/UC2_Fluorescence_microscope/blob/main/step_by_step.md#objective-1-inject-2-leds-combined-with-a-dichroic-filter-into-an-optical-fiber) |
|------------------------|-----------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| LED control Thorlabs   | <img src="https://github.com/Alienor134/CSL-forge/assets/20478886/7a2a338a-a87c-4639-b2c4-d9b3a00d9bf6" width=200> | [part documentation](https://www.thorlabs.com/newgrouppage9.cfm?objectgroup_id=2616)                                                                                                   |
| 4 LED control Thorlabs | <img src="https://github.com/Alienor134/CSL-forge/assets/20478886/d077a2f1-8ede-4693-9445-51e76ad375b5" width=200> | [part documentation](https://www.thorlabs.com/newgrouppage9.cfm?objectgroup_id=3832)                                                                                                   |
| LED control PCB        | <img src="https://github.com/Alienor134/CSL-forge/assets/20478886/131ebc6f-d036-47cb-bfe9-a0e0d8537a38" width=200> | [TODO]                                                                                                                                                                                 |

</div>

### Software

<div align="center">

| Name       | Requirements     | Illustration | Install  
|------------|------------------|---|-------------------------------------------------------------------------|          
| Arduino Software | Arduino | <img src="https://github.com/Alienor134/CSL-forge/assets/20478886/fb4fe25a-1233-48c3-a253-96301eb78fc6" width=100> | [download page](https://www.arduino.cc/en/software)      |                                                          
| CSL-serial | Python + Arduino |  <img src="https://github.com/Alienor134/CSL-forge/assets/20478886/512bd5d2-45b6-4945-bbb6-4ad7a2ac01b8" width=200> | [package details](https://github.com/SonyCSLParis/CSL-Serial/tree/main)  | [package details](https://github.com/SonyCSLParis/CSL-Serial/tree/main) |
| CSL-lights | Python + Arduino |  <img src="https://github.com/SonyCSLParis/CSL-Lights/blob/main/Images/square_wave_python.png" width=200> | [package details](https://github.com/SonyCSLParis/CSL-Lights)           |

</div>

## Motorized stages

### Hardware
<div align="center">

| XY-motorized stage     | <img src="https://user-images.githubusercontent.com/20478886/234917096-ce442fd7-9bc1-49f0-9840-b0620c93ff43.jpg" width=200>| [build details](https://github.com/SonyCSLParis/Motorized-stage/tree/main/XY-stage) |
|------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------|
| Z-focus (mix Thorlabs) | [<img src="https://user-images.githubusercontent.com/20478886/234916360-f88d8eee-468c-4019-a319-57cfc0e260fb.jpg" width=200>| [build detailsl](https://github.com/SonyCSLParis/Motorized-stage/tree/main/Z-stage/PiezoThorlabs) |
| Z-focus                | [<img src="https://user-images.githubusercontent.com/20478886/234916331-f735a618-023f-4e14-959b-d6b5563ef728.jpg" width=200> | [build details](https://github.com/SonyCSLParis/Motorized-stage/tree/main/Z-stage/FocusMicroscope) |

</div>

### Software

<div align="center">

| Name       | Requirements     | Illustration | Install                                                                      |
|------------|------------------|---|------------------------------------------------------------------------------|
| Arduino Software | Arduino | <img src="https://github.com/Alienor134/CSL-forge/assets/20478886/fb4fe25a-1233-48c3-a253-96301eb78fc6" width=100> | [download page](https://www.arduino.cc/en/software)      |
| CSL-serial | Python | <img src="https://github.com/Alienor134/CSL-forge/assets/20478886/512bd5d2-45b6-4945-bbb6-4ad7a2ac01b8" width=200> | [package details](https://github.com/SonyCSLParis/CSL-Serial/tree/main)      |
| CSL-stage  | Python | <img src="https://github.com/Alienor134/CSL-forge/assets/20478886/fbb23036-28d1-45de-9b28-e2367907fd89" width=200> | [package details](https://github.com/SonyCSLParis/Motorized-stage/tree/main)  | [package details](https://github.com/SonyCSLParis/Motorized-stage/tree/main) |

</div>





## Camera control

### Software

<div align="center">

| Name       | Requirements     | Illustration | Install                                                                      |
|------------|------------------|---|------------------------------------------------------------------------------|
| µ-Manager | µ-Manager | <img src="https://github.com/Alienor134/CSL-forge/assets/20478886/0a16ab4f-0797-4ca9-8ce4-9d63958ec30e" width=200> | [download page](https://micro-manager.org/Download_Micro-Manager_Latest_Release)      |
| CSL-Camera  | Python | [list of device support](https://micro-manager.org/Device_Support)  | [package details](https://github.com/SonyCSLParis/CSL-camera) |

</div>




## Microscope design

In [this repository](https://github.com/SonyCSLParis/UC2_Fluorescence_microscope/blob/main/step_by_step.md) we provide an example of build of a fluorescence microscope based on the [OpenUC2](https://github.com/openUC2/UC2_Fluorescence_microscope) library for the optical mounts.

<div align="center">
<img src="https://github.com/Alienor134/CSL-forge/assets/20478886/d9805ae5-42de-4376-99e6-44e9e6133c1c" width=400>
</div>

## Database and experiments

In [this repository](https://github.com/Alienor134/CSL-forge), we provide an extensive example of a project based on the microscope and libraries. It uses a database system to organise the experiments and save the output. 

<div align="center">
<img width="700" alt="plots" src="https://github.com/Alienor134/CSL-forge/assets/20478886/8bab56f3-c996-4d15-98d9-22fb675a1095">
</div>
