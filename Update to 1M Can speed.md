## Toolheadboard

1. cd to the Katapult directory
`cd ~/katapult`
2. Run make clean
`make clean KCONFIG_CONFIG=config.rp2040`
3. Open menuconfig
`make menuconfig KCONFIG_CONFIG=config.rp2040`



5. Quit and save the configuration
6. Run the make command to compile the firmware
`make KCONFIG_CONFIG=config.rp2040 -j4`
7. You should now have a katapult.uf2 file at ~/katapult/out/
