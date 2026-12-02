# Follow esoterical's guide. This page just gives the general flashing menuconfigs.


## 1. Toolheadboard klipper
1. Put your toolhead into katapult mode
2. cd to the Katapult directory
`cd ~/katapult`
3. Run make clean
`make clean KCONFIG_CONFIG=config.rp2040`
4. Open menuconfig
`make menuconfig KCONFIG_CONFIG=config.rp2040`

<img width="747" height="306" alt="image" src="https://github.com/user-attachments/assets/be76e302-b9c4-4c92-8c81-8a304e6a9bb5" />


6. Quit and save the configuration
7. Run the make command to compile the firmware
`make KCONFIG_CONFIG=config.rp2040 -j4`
8. You should now have a katapult.uf2 file at ~/katapult/out/


## 2. Linux Can UTC Hub

### Compile Katapult firmware
1. ssh into your klipper host console
2. cd to the Klipper directory
`cd ~/klipper`
4. Run make clean
`make clean KCONFIG_CONFIG=config.STM32G0B1`
5. Open menuconfig
`make menuconfig KCONFIG_CONFIG=config.STM32G0B1`

<img width="699" height="267" alt="image" src="https://github.com/user-attachments/assets/b34d62c1-4faf-4619-8725-abe2183344ff" />


## 3.Toolhead board (again). Klipper this time


### Compile Klipper for the toolhead board
1. ssh into your klipper host console
2. cd to the Klipper directory
`cd ~/klipper`
4. Run make clean
`make clean KCONFIG_CONFIG=config.rp2040`
5. Open menuconfig
`make menuconfig KCONFIG_CONFIG=config.rp2040`

<img width="682" height="232" alt="image" src="https://github.com/user-attachments/assets/a43da266-2d44-4c97-9b77-05db2f995026" />


**NOTE: Try disabling "step on both edges" if there are issues with CAN**


6. Quit and save the configuration
7. Run the make command to compile the firmware
`make KCONFIG_CONFIG=config.rp2040 -j4`
6. You should now have a `klipper.bin` file at `~/home/pi/klipper/out`
