# BTT Manta M8P v1.1 CAN Bridge Setup

When configuring the M8P in CAN bridge, klipper is configured as USB to CAN bus bridge. Be sure to keep the baud rate consistent between M8P and CB1/Pi in /etc/network/interfaces/can0.

For wiring, the two canbus ports on the M8P are connected in parallel. This means either port can be used for your toolhead can board. 

1). First, install CanBoot on your Raspberry Pi or CB1.

`sudo apt-get install git -y`

`git clone https://github.com/Arksine/CanBoot`

`cd CanBoot`

`make menuconfig`

Configure according to the below image:

![unnamed](https://user-images.githubusercontent.com/28210652/215528034-651cec4b-9140-4e14-a938-4ec0894d8b7f.png)

Press 'Q' then 'Y' to quit and save the config.

Use a program like WinSCP to pull the newly-created klipper.bin from the /out folder to your PC. 

While the Manta is powered off, place a jumper on the VUSB header (located directly under the LAN port of the M8P)

![Screenshot 2023-01-30 100953](https://user-images.githubusercontent.com/28210652/215531813-0155ca41-0fa0-4fab-abf8-0bce2f8f9a34.png)

Connect a USB C cable between PC and M8P.

On the Windows PC, open STM32CubeProgrammer and select the firmware to download to the Manta.

![image](https://user-images.githubusercontent.com/28210652/215533825-1bc6038f-e213-4577-b3c7-7ef351344c5a.png)

On the Manta, press and hold the Boot + Reset buttons, then let go of Reset, then Boot. This places the Manta in DFU mode. 

Click the Refresh icon in STM32CubeProgrammer until the Port changes from "No DFU" to "USB1", then click Connect. 

![image](https://user-images.githubusercontent.com/28210652/215534077-767807ee-3d44-4763-bd81-6051da81a81a.png)

