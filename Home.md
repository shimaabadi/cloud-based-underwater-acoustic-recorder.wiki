Welcome to the Cloud-based Underwater Acoustic Recorder wiki!

Underwater noise pollution has increased greatly in recent years due to human activities such as construction and transportation. There are more studies on high-intensity impulsive noises such as sonar, pile driving, and seismic exploration. However, potential effect of long-term exposure to low-intensity noises such as those due to bridge traffic is still unknown. To measure underwater noise level caused by bridge traffic, our group has designed and built an underwater acoustics recording package which is equipped with a hydrophone to measure noise, a Raspberry-Pi to control recordings, and a cellular modem to stream near real-time data to the cloud. 

The CUAR capsule is currently comprised of
* raspberry pi zero w
* Zoom U-22 Amplifier 
* Hydrophone
* Holograms 4g (low power) Nova USB modem for cellular IoT (replaced previously used Adafruit Fona 808) 
* 12v 5AH Duracell Deep Cycle Battery
*Adafruit Ultimate GPS Breakout
* Adafruit Ihgh Accuracy I2C temperature sensor
* generic 10 amp Solar Controller


During our first test in May 2018, the CUAR capsule was deployed approximately 100 ft from the SR-520 floating bridge and programmed to record for 15 minutes. A second audio sample, also 15 minutes in duration, was taken far from the bridge; these two samples were later compared to each other using the fast-Fourier-transform to observer the differences. Our first test confirms our hypothesis that the intensity of low frequency noise is much greater in areas closer to the bridge (purple) when compared to far away from the bridge (black). 
![](https://github.com/shimaabadi/cloud-based-underwater-acoustic-recorder/blob/master/ComparisonData.png)
