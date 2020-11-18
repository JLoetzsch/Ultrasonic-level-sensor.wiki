## Ultrasonic-level-sensor

The **ultrasonic-level-sensor (uls)** is a part of the master thesis _"Konstruktion und Erprobung von low-budget-Sensorik für die Füllstandsmessung in der Siedlungentwässerung"_ at the Institut für Siedlungs- und Industriewasserwirtschaft at the TU Dresden. The task was to build a level sensor with a logger unit and its own power supply based on the open-source Arduino platform and then test it. Der fertige Sensor ist in der **figure 1** dargestellt. During the test, the two ultrasonic sensors **HC-SR04** and the **JNS-SR04T** were examined with regard to their accuracy and suitability for use in urban drainage.

<img src="https://user-images.githubusercontent.com/70631304/92606397-2b6f3e80-f2b3-11ea-8f05-4b970a96bed0.JPG" data-canonical-src="https://user-images.githubusercontent.com/70631304/92606397-2b6f3e80-f2b3-11ea-8f05-4b970a96bed0.JPG" width="400" height="424" />

(figure 1: Ultrasonic-level-sensor (Uls))


***

### Table of content

 **1. Cost and Components**

 **2. Testing the ULS**
  
 **2.1 Distance Measuring** 
 
 **2.2  Distance Measuring to Water Surface**

 **2.3 Time Drift 
 
 **2.4 Field Test**  

 **3. Summary**    

***


## Cost and Components

In the following **table 1** are listed the components and the cost (state 09.2020). The stated costs partly do not correspond to the actual unit price, but to the price for multiple orders. The components are a realtimeclock ([RTC DS3231](https://www.az-delivery.de/products/ds3231-real-time-clock?variant=27476182729)), a [SD-Card Modul](https://www.az-delivery.de/products/copy-of-spi-reader-micro-speicherkartenmodul-fur-arduino?variant=6107610710043), a sensor for temperature [DS18B20](https://www.az-delivery.de/products/2er-set-ds18b20-mit-3m-kabel?_pos=7&_sid=e86faebe5&_ss=r), the case for the [logger unit](https://www.amazon.de/Xcase-Universal-Box-wasserdichter-Transportboxen/dp/B005F7Y1TO/ref=sxts_sxwds-bia-wc-drs1_0?__mk_de_DE=%C3%85M%C3%85%C5%BD%C3%95%C3%91&cv_ct_cx=wasserdichte+box&dchild=1&keywords=wasserdichte+box&pd_rd_i=B005F7Y1TO&pd_rd_r=f6992545-f2d0-4ec3-a1a8-39e734fa86df&pd_rd_w=VyCWJ&pd_rd_wg=tuop9&pf_rd_p=578deb70-f9b7-4aa5-9f96-98765f2717c8&pf_rd_r=F72BWAD0TVE7PFGH7EPS&psc=1&qid=1602072768&sr=1-1-5a42e879-3844-4142-9c14-e77fe027c877), the case for the [sensor unit](https://www.amazon.de/Aufbewahrungsbox-Shockproof-Druckfest-Wasserdicht-Aufbewahrungskoffer/dp/B07FZ4NT8D/ref=sxts_sxwds-bia-wc-drs1_0?__mk_de_DE=%C3%85M%C3%85%C5%BD%C3%95%C3%91&cv_ct_cx=outdoor+box&dchild=1&keywords=outdoor+box&pd_rd_i=B07FZ4NT8D&pd_rd_r=5b094836-fa61-4691-959a-59cb71a44782&pd_rd_w=uCIfG&pd_rd_wg=2pp7H&pf_rd_p=578deb70-f9b7-4aa5-9f96-98765f2717c8&pf_rd_r=TAFCCN40RFE0ATGK9ABZ&psc=1&qid=1602072742&sr=1-1-5a42e879-3844-4142-9c14-e77fe027c877), powerbank, [Batteries](https://www.nkon.nl/de/rechargeable/li-ion/18650-size/samsung-inr18650-35e.html?gclid=CjwKCAjwzvX7BRAeEiwAsXExo2gBQz5Xn-bGz6dLVuZXGeIqv9mKMKh-3jlvEHnZgmDelMSyQRwOKRoCd4QQAvD_BwE), the microcontroller [Arduino Nano](https://www.az-delivery.de/products/nano-v3-mit-ch340-arduino-kompatibel?variant=5041534107675) and [Arduino Mini Pro](https://www.az-delivery.de/products/pro-mini-100-arduino-kompatibel?variant=19691164893280), the sensors [HC-SR04](https://www.az-delivery.de/products/3er-set-hc-sr04-ultraschallmodule?variant=6107570339867) and [JNS-SR04T](https://www.amazon.de/KeeYees-Ultraschall-Integriert-Wasserdicht-Ultraschallsonde/dp/B07V5H344W/ref=sr_1_2?dchild=1&keywords=jns+sr04&qid=1602073317&sr=8-2) and the cables with [0,6mm²](https://www.amazon.de/AOHEWEI-Adriges-Anh%C3%A4nger-Wohnwagen-Industrie/dp/B07R4M7HXN/ref=sr_1_13?__mk_de_DE=%C3%85M%C3%85%C5%BD%C3%95%C3%91&dchild=1&keywords=0%2C6mm%C2%B2+kabel+5m&qid=1602072901&sr=8-13) and [0,34mm²](https://www.amazon.de/gp/product/B07TJYH7QM/ref=ppx_yo_dt_b_asin_title_o05_s00?ie=UTF8&psc=1).

<p>(table 1: List of Costs)</p>

| Components| Cost [€] |
| ------------- | ------------- |
| RTC DS3231  | 3.83  |
| SD-Card Modul  | 2.16  |
| Temp DS18B20  | 2.94  |
| Big box  | 10.98  |
| Littlebox  | 8.00  |
| Powerbank without Batteries  | 14.95  |
| Batteries Samsung INR18650-35E 4x  | 16.80  |
| <div class="text-blue mb-2"> Arduino Nano</div> / Arduino Mini Pro  | 5.00/3.22  |
| Sensor JNS-SR04T/ HCR SR04 | 8.09/ 2.00  |
| Wire 5m 0,6mm² / 0,34mm² | 17.89/ 11.30  |
|total = | 77.95/ 92.65 |


The cost of the ULS is between 70€ and € 95. Other necessary small parts are not included in the invoice. Notes on construction can be found in the attached master's thesis and in the video (insert here).

Some important points about the construction: 
* make sure that the powerbank does not have an automatic undervoltage shutdown
* the measuring device requires a real-time clock because the microcontroller has a strong time drift
* the longer the cable between the Arduino and the sensor, the more the accuracy decreases. The reason for this is the I²C communication protocol, which is reaching its physical limits
* a separate construction of the sensor and logger unit offers the advantage of a lighter sensor unit, which is easier to install and in the event of an overflow event only part of the measuring device is destroyed


## 2. Testing the ULS
### 2.1 Distance Measuring
The distance measuring is intended to examine the accuracy of the two used sensors. Here, as shown in **figure 2**, the sensor unit is aligned parallel to a smooth wall and a previously defined distance is set. In the evaluation, a statement about the accuracy of both sensors can be made by determining the standard deviation and the difference between the mean value of the measurement and the set distance. The duration of the experiment is around three days with a measurement interval of one second. The temperature was taken into account when calculating the individual measured values.

<img src="https://user-images.githubusercontent.com/70631304/93771237-87c04f80-fc1d-11ea-8d87-f0cb935c0f03.jpeg" data-canonical-src="https://user-images.githubusercontent.com/70631304/93771237-87c04f80-fc1d-11ea-8d87-f0cb935c0f03.jpeg" width="400" height="352" />
<p>(fiure 2: Distance Measuring)</p>

**figure 3** shows the results of distance measuring with the HC-SR04. Deutlich zu erkennen ist die deutliche Erhöhung der Streuung mit zunehmenden Abstand. The clear increase in the scatter with increasing distance can be clearly seen. The standard deviation σ increases from 0.2 to 0.5 cm at a distance of 25 to 203 cm. The deviations in the difference between the target value and the mean value are distributed irregularly and are between 0.5 and 1.3 cm.

<img src="https://user-images.githubusercontent.com/70631304/93771718-2cdb2800-fc1e-11ea-9c49-06cc5ed37034.png
" data-canonical-src="https://user-images.githubusercontent.com/70631304/93771718-2cdb2800-fc1e-11ea-9c49-06cc5ed37034.png" width="600" height="948" />
<p>(figure 3: Results od distance measuring with HC-SR04)</p>

In the second test run the JNS-SR04T was examined in more detail. The results are shown in the following **figure 4**. Similar to the HC-SR04 the standard deviation σ increases with the distance. However the JNS-SR04T is smaller and lies between 0.1 and 0.2 cm. The difference between the mean value and the setpoint is similar to the HC-SR04. At a distance of 200cm this difference is noticeably high and is probably due to a measurement error.

<img src="https://user-images.githubusercontent.com/70631304/93771850-572ce580-fc1e-11ea-95c1-ba8ba598a745.png" data-canonical-src="https://user images.githubusercontent.com/70631304/93771850-572ce580-fc1e-11ea-95c1-ba8ba598a745.png" width="600" height="948" /> 
<p>(figure 4: Results of distance meausring with JNS-SR04T)</p>

<p>The results show that the JNS-SR04T is slightly more accurate than the HC-SR04. However, both sensors are sufficiently accurate for level measurement. If you want to save money, the HC-SR04 ultrasonic sensor is recommended. The JNS-SR04T is particularly recommended due to its weatherproof housing, as it offers more protection than the HC-SR04 when used in municipal water management.</p>


### 2.2 Distance Measuring to Water Surface

<p>In a further experiment, the behavior of the sensors to a water surface is to be examined. For this purpose, the sensors are hung over a water basin with the dimensions 1000x1000x150mm and aligned in parallel (see Figure 5). The distance between the sole and the sensor was around 100cm. The exact distance was determined anew with each attempt. The measurement interval was one second and the test lasted about 3 days. In order to find out how the sensors behave when the water surface is moving, a small aquarium pump was placed in the tank in a second run. This creates bumps on the water surface, which can influence the reflection of the ultrasonic waves.</p>

<img src="https://user-images.githubusercontent.com/70631304/93771178-72e3bc00-fc1d-11ea-9805-d3ba38136bf4.jpeg" data-canonical-src="https://user-images.githubusercontent.com/70631304/93771178-72e3bc00-fc1d-11ea-9805-d3ba38136bf4.jpeg" width="400" height="532" />
<p>(figure 5: Experimental setup distance measurement to the water surface)</p>

<p>Figure 6 shows the results of both test runs with the JNS-SR04T. The upper graphic shows the results for a smooth water surface and the lower for a moving one. When measuring to a smooth water surface, the graphic is similar to the simple distance measurement at 100cm. The measurement of a moving water surface, on the other hand, shows a greater scatter. In absolute numbers, the standard deviation for both runs is 0.2 cm and the difference between the mean and the distance is approximately 2 cm. This means that a deterioration in the results due to a moving water surface cannot be proven. </p>

<img src="https://user-images.githubusercontent.com/70631304/93893760-4d72b300-fcee-11ea-90cf-49ef9cf3190d.png" data-canonical-src="https://user-images.githubusercontent.com/70631304/93893760-4d72b300-fcee-11ea-90cf-49ef9cf3190d.png" width="600" height="630" />
<p>(figure 6: Results distance measurement to the water surface with JNS-SR04T)</p>

<p>The results with the HC-SR04 are shown in Figure 7. Similar to the JNS-SR04, a large spread can be seen in the second run, but here, too, the absolute numbers show no difference between the tests. The standard deviation here is 0.4 cm and the difference between the mean and the distance is 2.2 cm.</p>

<img src="https://user-images.githubusercontent.com/70631304/93893672-3207a800-fcee-11ea-8619-63a0600e8dd5.png" data-canonical-src="https://user-images.githubusercontent.com/70631304/93893672-3207a800-fcee-11ea-8619-63a0600e8dd5.png" width="600" height="630" />
<p>(figure 7: Results distance measurement to the water surface with HC-SR04)</p>

<p>In conclusion, no difference between smooth and moving water surface could be determined for any of the sensors. The influence of a more deformed water surface could be investigated further.</p>

### 2.3 Time Drift
<p>In addition to the tests on the sensors, aspects of the other components were also checked. This includes the investigation of the temporal drift of the Arduino Nano and the built-in real-time clock DS3231. The goal was to find out whether the Arduino Nano can reliably query and save the data in terms of time without the real-time clock. For this purpose, a sketch was written that lets the microcontroller count up every second. The program [CoolTerm] (https://coolterm.en.lo4d.com/windows) enables the serial output to be saved on a computer and provided with a time stamp of the synchronized computer clock. Three test runs of different lengths were made. The results are listed in Table 3. It can be clearly seen here that after just half a day the time offset of 850 s or 14.2 min. The time offset is a constant 1.2s / min and therefore the data can no longer be reliably assigned in terms of time.</p>

table 3: Results with Arduino Nao
| t<sub>L</sub> [d] | Δt [s] |
| ------------- | ------------- |
| 0.5  | 850  |
| 1.0  | 1709  |
| 1.5  | 2616  |

<p>In the second part, the time offset of the real time clock was examined. For this purpose, part of Sketch was changed so that the real-time clock is output serially every second. The serial output is recorded again with the CoolTerm program. Since a slight drift is to be expected, the test time of four days was chosen. After about 4.1d there was a time lag of one second.</p>

table 4: Results with real time clock
| t<sub>L</sub> [d] | Δt [s] |
| ------------- | ------------- |
| 4.1  | ~1 |



### 2.4 Field Test Lockwitzbach
The field test took place at the Lockwitzbach in Dresden. For this purpose, the sensors (see ** figure 8 **) were attached to the masonry of a steel bridge using angled perforated plates. The distance from the bottom to the sensor could be determined from the water level and the distance from the water surface to the sensor. The test duration was 3 weeks with a measurement interval of one minute.

<img src="https://user-images.githubusercontent.com/70631304/93893222-aee65200-fced-11ea-8526-3ce377d1ae7a.jpg" data-canonical-src="https://user-images.githubusercontent.com/70631304/93893222-aee65200-fced-11ea-8526-3ce377d1ae7a.jpg" width="400" height="408" />
<p>(figure 8: Experimental setup at Lockwitzbach)</p>

** Figure 9 ** shows the results of the field test. Due to a technical defect, the measuring device with the JNS-SR04T failed in the second week. When replacing the batteries, a cable connection had come loose. This constructive weakness has been remedied. The blue data points show the measurement data of the comparison sensor ** Nivus Compact **

<img src="https://user-images.githubusercontent.com/70631304/93892030-5f535680-fcec-11ea-96b9-2ac441b0b8d1.png" data-canonical-src="https://user-images.githubusercontent.com/70631304/93892030-5f535680-fcec-11ea-96b9-2ac441b0b8d1.png" width="600" height="318" />
<p>(figure 9: results field test)</p>

## 3 Summary
The results of the tests show that both ultrasonic sensors are suitable for level measurement in urban water management. The JNS-SR04T has a slightly higher accuracy than the HC-SR04 and is also preferable due to its weatherproof design. It should be noted that the ULS cannot be used in areas with an explosive atmosphere due to the lack of EX protection. Overall, the open-source platform Arduino offers great potential in water management. With ready-made components and simple programming, alternatives to industrial products can be created. It is possible to link various sensors with an Arduino in order to record more parameters relevant to water management. Simple control and regulation commands can also be executed with an Arduino. This could save costs in research and business.
