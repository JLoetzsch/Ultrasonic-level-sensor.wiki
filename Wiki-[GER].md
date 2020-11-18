## Ultrasonic-level-sensor

Der **ultrasonic-level-sensor (uls)** ist Bestandteil der Masterarbeit _"Konstruktion und Erprobung von low-budget-Sensorik für die Füllstandsmessung in der Siedlungentwässerung"_ am Institut für Siedlungs- und Industriewasserwirtschaft der TU Dresden. Die Aufgabe war es auf Grundlage der open-source Plattform Arduino einen Füllstandsensor mit Loggereinheit und eigener Stromversorgung zu bauen und im Anschluss zu testen. Der fertige Sensor ist in der **Abbildung 1** dargestellt. Bei der Erprobung wurden die zwei Ultraschallsensoren **HC-SR04** und der **JNS-SR04T** hinsichtlich ihrer Genauigkeit und Einsatztauglichkeit in der Siedlungsentwässerung untersucht. 

<img src="https://user-images.githubusercontent.com/70631304/92606397-2b6f3e80-f2b3-11ea-8f05-4b970a96bed0.JPG" data-canonical-src="https://user-images.githubusercontent.com/70631304/92606397-2b6f3e80-f2b3-11ea-8f05-4b970a96bed0.JPG" width="400" height="424" />

(Abbildung 1: Ultrasonic-level-sensor (Uls))


***

### Inhaltsverzeichnis

 **1. Kosten und Bauteile**

 **2. Erprobung des ULS**
  
 **2.1 Einfache Abstandsmessung** 
 
 **2.2 Abstandsmessung zu Wasseroberfläche** 
 
 **2.3 Zeitlicher Drift**

 **2.4 Feldversuch**  

 **3. Zusammenfassung**    

***


## Kosten und Bauteile

In der folgenden **Tabelle 1** sind die Komponenten und deren Kosten aufgelistet (stand 09.2020). Die angegebenen Kosten entsprechen teilweise nicht dem tatsächlichen Stückpreis, sondern dem Preis bei einer Mehrfachbestellung. Zu den Komponenten gehören eine Echtzeituhr ([RTC DS3231](https://www.az-delivery.de/products/ds3231-real-time-clock?variant=27476182729)), ein [SD-Card Modul](https://www.az-delivery.de/products/copy-of-spi-reader-micro-speicherkartenmodul-fur-arduino?variant=6107610710043), ein Temperatursensor [DS18B20](https://www.az-delivery.de/products/2er-set-ds18b20-mit-3m-kabel?_pos=7&_sid=e86faebe5&_ss=r), das Gehäuse für die [Loggereinheit](https://www.amazon.de/Xcase-Universal-Box-wasserdichter-Transportboxen/dp/B005F7Y1TO/ref=sxts_sxwds-bia-wc-drs1_0?__mk_de_DE=%C3%85M%C3%85%C5%BD%C3%95%C3%91&cv_ct_cx=wasserdichte+box&dchild=1&keywords=wasserdichte+box&pd_rd_i=B005F7Y1TO&pd_rd_r=f6992545-f2d0-4ec3-a1a8-39e734fa86df&pd_rd_w=VyCWJ&pd_rd_wg=tuop9&pf_rd_p=578deb70-f9b7-4aa5-9f96-98765f2717c8&pf_rd_r=F72BWAD0TVE7PFGH7EPS&psc=1&qid=1602072768&sr=1-1-5a42e879-3844-4142-9c14-e77fe027c877), das Gehäuse für die [Sensoreinheit](https://www.amazon.de/Aufbewahrungsbox-Shockproof-Druckfest-Wasserdicht-Aufbewahrungskoffer/dp/B07FZ4NT8D/ref=sxts_sxwds-bia-wc-drs1_0?__mk_de_DE=%C3%85M%C3%85%C5%BD%C3%95%C3%91&cv_ct_cx=outdoor+box&dchild=1&keywords=outdoor+box&pd_rd_i=B07FZ4NT8D&pd_rd_r=5b094836-fa61-4691-959a-59cb71a44782&pd_rd_w=uCIfG&pd_rd_wg=2pp7H&pf_rd_p=578deb70-f9b7-4aa5-9f96-98765f2717c8&pf_rd_r=TAFCCN40RFE0ATGK9ABZ&psc=1&qid=1602072742&sr=1-1-5a42e879-3844-4142-9c14-e77fe027c877), Powerbank, [Batterien](https://www.nkon.nl/de/rechargeable/li-ion/18650-size/samsung-inr18650-35e.html?gclid=CjwKCAjwzvX7BRAeEiwAsXExo2gBQz5Xn-bGz6dLVuZXGeIqv9mKMKh-3jlvEHnZgmDelMSyQRwOKRoCd4QQAvD_BwE), die Microcontroller [Arduino Nano](https://www.az-delivery.de/products/nano-v3-mit-ch340-arduino-kompatibel?variant=5041534107675) und [Arduino Mini Pro](https://www.az-delivery.de/products/pro-mini-100-arduino-kompatibel?variant=19691164893280), die Sensoren [HC-SR04](https://www.az-delivery.de/products/3er-set-hc-sr04-ultraschallmodule?variant=6107570339867) und [JNS-SR04T](https://www.amazon.de/KeeYees-Ultraschall-Integriert-Wasserdicht-Ultraschallsonde/dp/B07V5H344W/ref=sr_1_2?dchild=1&keywords=jns+sr04&qid=1602073317&sr=8-2) und die Kabel mit [0,6mm²](https://www.amazon.de/AOHEWEI-Adriges-Anh%C3%A4nger-Wohnwagen-Industrie/dp/B07R4M7HXN/ref=sr_1_13?__mk_de_DE=%C3%85M%C3%85%C5%BD%C3%95%C3%91&dchild=1&keywords=0%2C6mm%C2%B2+kabel+5m&qid=1602072901&sr=8-13) und [0,34mm²](https://www.amazon.de/gp/product/B07TJYH7QM/ref=ppx_yo_dt_b_asin_title_o05_s00?ie=UTF8&psc=1).


<p>(Tabelle 1: Kostenauflistung)</p>

| Bauteil | Kosten [€] |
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

Die Kosten des ULSs belaufen sich zwischen 70€ und 95€. Andere notwendige Kleinteile sind in der Rechnung nicht enthalten. Hinweise zur Konstruktion lassen sich aus der beigelegten Masterarbeit entnehmen und dem Video (hier einfügen).

Ein paar wichtige Punkte die während der Konstruktion aufgefallen sind:
* bei der Powerbank darauf achten, dass diese nicht über eine automatische Unterspannungsabschlatung verfügt 
* das Messgerät benötigt eine Echtzeituhr, da der Microcontroller über einen starken Zeitdrift verfügt
* je länger das Kabel zwischen Arduino und Sensor, desto mehr nimmt die Genauigkeit ab, der Grund dafür ist das Kommunikationsprotokoll I²C, welches hierbei an seine physikalischen Genzen stößt
* eine getrennte Bauweise von Sensor- und  Loggereinheit bietet den Vorteil einer leichtere Sensoreinheit, welche sich einfacher einbauen lässt und im Fall eines Überstauereignis wird nur ein Teil des Messgerätes zerstört

## 2. Erprobung des ULS

### 2.1 Einfache Abstandsmessung
Die einfache Abstandsmessung soll die Genauigkeit der zwei verwendeten Sensoren untersuchen. Hierbei wird, wie in **Abbildung 2** dargestellt, die Sensoreinheit parallel zu einer glatten Wand ausgerichtet und ein vorher definierter Abstand eingestellt. In der Auswertung lässt sich durch Bestimmung der Standardabweichung und der Differenz aus dem Mittelwert der Messung und dem eingestellten Abstand eine Aussage zur Genauigkeit beider Sensoren treffen. Die Versuchsdauer beträgt jeweils circa drei Tage bei einem Messintervall von einer Sekunde. Die Temperatur wurde bei der Berechnung der Einzelmesswerte mit berücksichtigt.

<img src="https://user-images.githubusercontent.com/70631304/93771237-87c04f80-fc1d-11ea-8d87-f0cb935c0f03.jpeg" data-canonical-src="https://user-images.githubusercontent.com/70631304/93771237-87c04f80-fc1d-11ea-8d87-f0cb935c0f03.jpeg" width="400" height="352" />
<p>(Abbildung 2: Einfache Abstandsmessung)</p>

Die **Abbildung 3** zeigt die Ergebnisse der einfachen Abstandsmessung des HC-SR04. Deutlich zu erkennen ist die deutliche Erhöhung der Streuung mit zunehmenden Abstand. Die Standardabweichung σ steigert sich von 0,2 auf 0,5cm bei einem Abstand von 25 bis 203cm. Die Abweichungen bei der Differenz von Sollwert und Mittelwert sind unregelmäßig verteilt und liegen zwischen 0,5 bis 1,3cm.

<img src="https://user-images.githubusercontent.com/70631304/93771718-2cdb2800-fc1e-11ea-9c49-06cc5ed37034.png
" data-canonical-src="https://user-images.githubusercontent.com/70631304/93771718-2cdb2800-fc1e-11ea-9c49-06cc5ed37034.png" width="600" height="948" />
<p>(Abbildung 3: Ergebnisse einfache Abstandsmessung mit HC-SR04)</p>

<p>Im zweiten Versuchsdurchlauf wurde der JNS-SR04T näher untersucht. Die Ergebnisse sind in der folgenden Abbilung 4 dargestellt. Ähnlich zum HC-SR04 steigt die Standardabweichung σ zunehmend mit dem Abstand. Jedoch ist beim JNS-SR04T geringer und liegt zwischen 0,1 und 0,2cm. Die Differenz von Mittelwert zu Sollwert verhält sich ähnlich zum HC-SR04. Bei einem Abstand von 200cm ist diese Differnz auffallend hoch und ist vermutlich durch einen Messfehler zu begründen.</p>
 
<img src="https://user-images.githubusercontent.com/70631304/93771850-572ce580-fc1e-11ea-95c1-ba8ba598a745.png" data-canonical-src="https://user images.githubusercontent.com/70631304/93771850-572ce580-fc1e-11ea-95c1-ba8ba598a745.png" width="600" height="948" /> 
<p>(Abbildung 4: Ergebnisse einfache Abstandsmessung mit JNS-SR04T)</p>

<p>Aus den Ergebnissen geht hervor, dass der JNS-SR04T im geringen Maße genauer ist als der HC-SR04. Beide Sensoren sind aber für die Füllstandsmessung ausreichend genau. Soll Geld gesparrt werden empfiehlt sich der HC-SR04 Ultraschallsensor. Der JNS-SR04T ist insbesondere durch sein witterungsfestes Gehäuse zu empfehlen, da dieses im Einsatz in der Siedlungswasserwirtschaft mehr Schutz bietet als der HC-SR04.</p>


### 2.2 Abstandsmessung zu Wasseroberfläche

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

### 2.3 Zeitlicher Drift
<p>Neben den Versuchen zu den Sensoren wurden auch Aspekte der anderen Komponenten geprüft. Dazu gehört die Untersuchung zum zeitlichen Drift des Arduino Nano und der verbauten Echtzeituhr DS3231. Das Ziel war es herauszufinden, ob der Arduino Nano auch ohne die Echtzeiuhr die Daten zeitlich zuverlässig abfragt und speichert. Hierfür wurde ein Sketch geschrieben, der den Microcontroller im Sekundentakt hochzählen lässt. Das Program [CoolTerm](https://coolterm.en.lo4d.com/windows) ermöglicht die serielle Ausgabe auf einem Computer zu speichern und diese mit einem Zeitstempel der synchronisierten Computeruhr zu versehen. Es wurden drei Versuchsdurchläufe mit unterschiedlicher Länge gemacht. Die Ergebnisse sind in Tabelle 3 aufgelistet. Hierbei ist deutlich zu erkennen, dass bereits nach einem halben Tag der zeitliche Versatz 850s oder 14,2 min. Der zeitliche Versatz beträgt Konstant 1,2s/min und somit kann man die Daten nicht mehr zuverlässig zeitlich zuordnen.</p>

Tabelle 3: Ergebnisse mit Arduino Nano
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



### 2.5 Feldversuch am Lockwitzbach
Der Feldversuch fand am Lockwitzbach in Dresden statt. Hierfür wurden die Sensoren (siehe **Abbildung 8**) mit Winkel-Lochplatten am Mauerwerk einer Stahlbrücke angebracht. Aus dem Wasserstand und dem Abstand Wasseroberfläche zum Sensor konnte der Abstand Sohle zu Sensor ermittelt werden. Die Versuchsdauer betrug 3 Wochen bei einem Messintervall von einer Minute.  

<img src="https://user-images.githubusercontent.com/70631304/93893222-aee65200-fced-11ea-8526-3ce377d1ae7a.jpg" data-canonical-src="https://user-images.githubusercontent.com/70631304/93893222-aee65200-fced-11ea-8526-3ce377d1ae7a.jpg" width="400" height="408" />
<p>(Abbildung 8: Versuchseinrichtung am Lockwitzbach)</p>

In der **Abbildung 9** sind die Ergebnisse des Feldversuches dargestellt. Durch einen technischen defekt gab es in der zweiten Woche einen Ausfall des Messgerätes mit dem JNS-SR04T. Beim Austausch der Akkus hatte sich eine Kabelverbindung gelöst. Diese konstruktive Schwäche wurde aber behoben. Die blauen Datenpunkte zeigen die Messdaten des Vergleichsensors **Nivus Compact**.  

<img src="https://user-images.githubusercontent.com/70631304/93892030-5f535680-fcec-11ea-96b9-2ac441b0b8d1.png" data-canonical-src="https://user-images.githubusercontent.com/70631304/93892030-5f535680-fcec-11ea-96b9-2ac441b0b8d1.png" width="600" height="318" />
<p>(Abbildung 9: Ergebnisse Feldversuch)</p>

## 3 Summary
Aus den Ergebnissen der Versuche geht hervor, dass beide Ultraschall Sensoren sich für die Füllstandsmessung in der  Siedlungswasserwirtschaft eignen. Der JNS-SR04T weißt eine gering höhrere Genauigkeit im Vergleich zum HC-SR04 auf und ist zudem durch seine witterungsfesten Bauweise zu bevorzugen. Es ist zubeachten, dass der ULS lässt sich auf Grund des fehlenden EX-Schutzes nicht in Bereichen mit explosionsfähiger Atmosphäre einsetzen lässt. Instgesamt bietet die open-source Plattform Arduino ein großes Potential in der Wasserwirtschaft. Mit vorgefertigen Komponenten und leichter Programmierung lassen sich Alternativen zu Produkten aus der Industrie schaffen. Es besteht die Möglichkeit verschiedenste Sensoren mit einem Arduino zu verknüpfen, um mehr wasserwirtschaftlich Relevante Parameter zu erfassen. Auch lassen sich einfache Steuer- und Regelbefehle mit einem Arduino ausführen. Somit könnten Kosten in der Forschung und Wirtschaft gesparrt werden.