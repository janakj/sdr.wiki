
# RX/TX switching on LimeSDR
GPIO pin 0 can be configured to go high when samples are being sent to the LMS chip. This feature can be used, for example, to implement RX/TX switching. To enable this feature, write 0xFFFE to the FPGA register 0x00C0.

# Links
### Power Amplifiers
* [KUHNE electronic](https://www.kuhne-electronic.de/funk/en/shop/industrial/prof-power-amplifier/)
### GUI Applications
* [SDRangel](https://github.com/f4exb/sdrangel)
* [QRadioLink](http://qradiolink.org/)
* [Kukuruku](https://brmlab.cz/user/jenda/kukuruku) - Implements a client-server architecture
* [gqrx](http://gqrx.dk/)
