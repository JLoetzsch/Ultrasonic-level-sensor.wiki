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

The cost of the ULS is between € 70 and € 95. Other necessary small parts are not included in the invoice. Notes on construction can be found in the attached master's thesis and in the video (insert here).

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
<p>(Abbildung 4: Ergebnisse einfache Abstandsmessung mit JNS-SR04T)</p>

<p>Aus den Ergebnissen geht hervor, dass der JNS-SR04T im geringen Maße genauer ist als der HC-SR04. Beide Sensoren sind aber für die Füllstandsmessung ausreichend genau. Soll Geld gesparrt werden empfiehlt sich der HC-SR04 Ultraschallsensor. Der JNS-SR04T ist insbesondere durch sein witterungsfestes Gehäuse zu empfehlen, da dieses im Einsatz in der Siedlungswasserwirtschaft mehr Schutz bietet als der HC-SR04.</p>


### 2.2 Distance Measuring to Water Surface

<p>In einem weiteren Versuch soll das Verhalten der Sensoren zu einer Wasseroberfläche untersucht werden. Hierfür werden die Sensoren über ein Wasserbecken mit den Maßen 1000x1000x150mm gehängt und parallel ausgerichtet (siehe Abbildung 5). Der Abstand zwischen Sohle und Sensor betrug circa 100cm. Der genaue Abstand wurde bei jedem Versuch neu bestimmt. Das Messintervall betrug eine Sekunde und die Versuchsdauer circa 3 Tage. Um herauszufinden, wie sich die Sensoren bei einer bewegten Wasseroberfläche verhalten, wurde in einem zweiten Durchlauf eine kleine Aquariumspumpe in das Becken gelegt. Diese erzeugt auf der Wasseroberfläche Unebenheiten, welche die Reflektion der Ultraschallwellen beeinflussen können.</p>

<img src="https://user-images.githubusercontent.com/70631304/93771178-72e3bc00-fc1d-11ea-9805-d3ba38136bf4.jpeg" data-canonical-src="https://user-images.githubusercontent.com/70631304/93771178-72e3bc00-fc1d-11ea-9805-d3ba38136bf4.jpeg" width="400" height="532" />
<p>(Abbildung 5: Versuchsaufbau Abstandsmessung zu Wasseroberfläche)</p>

<p>In der Abbildung 6 sind die Ergebnisse beider Versuchsdurchläufe mit dem JNS-SR04T dargestellt. Die obere Grafik zeigt die Ergebnisse zu einer glatten Wasseroberfläche und die unteren zu einer bewegten. Bei der Messung zu einer glatten Wasseroberfläche ähnelt sich die Grafik zu der einfachen Abstandsmessung bei 100cm. Die Messung zu einer bewegten Wasseroberfläche hingegen weist eine größere Streuung auf. In absoluten Zahlen beträgt die Standardabweichung bei beiden Durchläufen 0,2cm und die Differenz von Mittelwert und Abstand circa 2cm. Damit lässt sich eine Verschlechterung der Ergebnisse durch eine bewegte Wasseroberfläche nicht nachweisen. </p>

<img src="https://user-images.githubusercontent.com/70631304/93893760-4d72b300-fcee-11ea-90cf-49ef9cf3190d.png" data-canonical-src="https://user-images.githubusercontent.com/70631304/93893760-4d72b300-fcee-11ea-90cf-49ef9cf3190d.png" width="600" height="630" />
<p>(Abbildung 6: Ergebnisse Abstandsmessung zu Wasseroberfläche mit JNS-SR04T)</p>

<p>Die Ergebnisse mit dem HC-SR04 sind in der Abbildung 7 dargestellt. Ähnlich wie beim JNS-SR04 ist beim zweiten Durchlauf eine größe Streuung zu erkennen, aber auch hier weisen die absoluten Zahlen keinen Unterschied zwischen den Versuchen auf. Die Standardabweichung beträgt hier jeweils 0,4cm und die Differnz von Mittelwert zu Abstand jeweils 2,2cm.</p>

<img src="https://user-images.githubusercontent.com/70631304/93893672-3207a800-fcee-11ea-8619-63a0600e8dd5.png" data-canonical-src="https://user-images.githubusercontent.com/70631304/93893672-3207a800-fcee-11ea-8619-63a0600e8dd5.png" width="600" height="630" />
<p>(Abbildung 7: Ergebnisse Abstandsmessung zu Wasseroberfläche mit HC-SR04)</p>

<p>Abschließend konnte bei keinem der Senoren ein Unterschied zwischen glatter und bewegter Wasseroberfläche festgestellt werden. Weiter untersucht werden könnte der Einfluss einer stärker verformten Wasseroberfläche.</p>

### 2.3 Time Drift
<p>Neben den Versuchen zu den Sensoren wurden auch Aspekte der anderen Komponenten geprüft. Dazu gehört die Untersuchung zum zeitlichen Drift des Arduino Nano und der verbauten Echtzeituhr DS3231. Das Ziel war es herauszufinden, ob der Arduino Nano auch ohne die Echtzeiuhr die Daten zeitlich zuverlässig abfragt und speichert. Hierfür wurde ein Sketch geschrieben, der den Microcontroller im Sekundentakt hochzählen lässt. Das Program [CoolTerm](https://coolterm.en.lo4d.com/windows) ermöglicht die serielle Ausgabe auf einem Computer zu speichern und diese mit einem Zeitstempel der synchronisierten Computeruhr zu versehen. Es wurden drei Versuchsdurchläufe mit unterschiedlicher Länge gemacht. Die Ergebnisse sind in Tabelle 3 aufgelistet. Hierbei ist deutlich zu erkennen, dass bereits nach einem halben Tag der zeitliche Versatz 850s oder 14,2 min. Der zeitliche Versatz beträgt Konstant 1,2s/min und somit kann man die Daten nicht mehr zuverlässig zeitlich zuordnen.</p>

table 3: Ergebnisse mit Arduino Nano
| t<sub>L</sub> [d] | Δt [s] |
| ------------- | ------------- |
| 0.5  | 850  |
| 1.0  | 1709  |
| 1.5  | 2616  |

<p>Im zweiten Teil wurde der zeitliche Versatz der Echtzeituhr untersucht. Hierfür wurde Sketch aus Teil insofern verändert, dass jede Sekunde seriell die Uhrzeit der Echtzeiuhr ausgeben wird. Die serielle Ausgabe wird wieder mit dem Programm CoolTerm aufgezeichnet. Da mit einem geringen Drift zu rechnen ist, wurde die Versuchzeit von vier Tagen gewählt. Nach circa 4,1d ergab sich ein zeitlicher Versatz von einer Sekunde. </p>

Tabelle 4: Ergebnissse mit Echtzeituhr
| t<sub>L</sub> [d] | Δt [s] |
| ------------- | ------------- |
| 4.1  | ~1 |



### 2.4 Field Test Lockwitzbach
Der Feldversuch fand am Lockwitzbach in Dresden statt. Hierfür wurden die Sensoren (siehe **Abbildung 8**) mit Winkel-Lochplatten am Mauerwerk einer Stahlbrücke angebracht. Aus dem Wasserstand und dem Abstand Wasseroberfläche zum Sensor konnte der Abstand Sohle zu Sensor ermittelt werden. Die Versuchsdauer betrug 3 Wochen bei einem Messintervall von einer Minute.  

<img src="https://user-images.githubusercontent.com/70631304/93893222-aee65200-fced-11ea-8526-3ce377d1ae7a.jpg" data-canonical-src="https://user-images.githubusercontent.com/70631304/93893222-aee65200-fced-11ea-8526-3ce377d1ae7a.jpg" width="400" height="408" />
<p>(Abbildung 8: Versuchseinrichtung am Lockwitzbach)</p>

In der **Abbildung 9** sind die Ergebnisse des Feldversuches dargestellt. Durch einen technischen defekt gab es in der zweiten Woche einen Ausfall des Messgerätes mit dem JNS-SR04T. Beim Austausch der Akkus hatte sich eine Kabelverbindung gelöst. Diese konstruktive Schwäche wurde aber behoben. Die blauen Datenpunkte zeigen die Messdaten des Vergleichsensors **Nivus Compact**.  

<img src="https://user-images.githubusercontent.com/70631304/93892030-5f535680-fcec-11ea-96b9-2ac441b0b8d1.png" data-canonical-src="https://user-images.githubusercontent.com/70631304/93892030-5f535680-fcec-11ea-96b9-2ac441b0b8d1.png" width="600" height="318" />
<p>(Abbildung 9: Ergebnisse Feldversuch)</p>

## 3 Summary
Aus den Ergebnissen der Versuche geht hervor, dass beide Ultraschall Sensoren sich für die Füllstandsmessung in der  Siedlungswasserwirtschaft eignen. Der JNS-SR04T weißt eine gering höhrere Genauigkeit im Vergleich zum HC-SR04 auf und ist zudem durch seine witterungsfesten Bauweise zu bevorzugen. Es ist zubeachten, dass der ULS lässt sich auf Grund des fehlenden EX-Schutzes nicht in Bereichen mit explosionsfähiger Atmosphäre einsetzen lässt. Instgesamt bietet die open-source Plattform Arduino ein großes Potential in der Wasserwirtschaft. Mit vorgefertigen Komponenten und leichter Programmierung lassen sich Alternativen zu Produkten aus der Industrie schaffen. Es besteht die Möglichkeit verschiedenste Sensoren mit einem Arduino zu verknüpfen, um mehr wasserwirtschaftlich Relevante Parameter zu erfassen. Auch lassen sich einfache Steuer- und Regelbefehle mit einem Arduino ausführen. Somit könnten Kosten in der Forschung und Wirtschaft gesparrt werden.