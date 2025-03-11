#### 1. Why PiSugar is not able to power Raspberry Pi? Why PiSugar 2/3 cannot be detected on I2C bus?

The common cause of this issue is residual solder mask on the bottom of the Raspberry Pi's GPIO pins. The contact issue with the pogo pins may also cause data communication errors between PiSugar and the Raspberry Pi. 

You can gently scrape the solder points with a plastic tool to ensure a clean connection for the pogo pins. After that, try reinstalling the PiSugar on the bottom of the Raspberry Pi.

<img src="https://github.com/user-attachments/assets/d23c22bb-ca92-4b91-8f3b-75fd98985892" width="500">

#### 2. Can the PiSugar be used together with the official Raspberry Pi 5B Active Cooler?

Yes, it can. However, the mounting clips of the Active Cooler pass through the Raspberry Pi PCB and occupy some space at the bottom, which can interfere with the installation of the PiSugar. You simply need to modify the mounting clips as shown in the diagram, gently spread the legs of the plastic fasteners outwards, which allows for proper assembly of PiSugar.

<img src="https://github.com/user-attachments/assets/495dbbef-a613-423d-bfc9-f7300727df36" width="500">
<img src="https://github.com/user-attachments/assets/def7246e-be5e-4d24-ab24-2ed34efa75aa" width="500">


