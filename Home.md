## Ultrasonic-level-sensor

<img src="https://user-images.githubusercontent.com/70631304/92606397-2b6f3e80-f2b3-11ea-8f05-4b970a96bed0.JPG" data-canonical-src="https://user-images.githubusercontent.com/70631304/92606397-2b6f3e80-f2b3-11ea-8f05-4b970a96bed0.JPG" width="400" height="424" />

(Picture of the full device)

## Costs

| Component | Costs [€] |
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

## Methods

### Simple Disatance Measuring

<img src="https://user-images.githubusercontent.com/70631304/93771237-87c04f80-fc1d-11ea-8d87-f0cb935c0f03.jpeg" data-canonical-src="https://user-images.githubusercontent.com/70631304/93771237-87c04f80-fc1d-11ea-8d87-f0cb935c0f03.jpeg" width="400" height="352" />

<img src="https://user-images.githubusercontent.com/70631304/93771850-572ce580-fc1e-11ea-95c1-ba8ba598a745.png" data-canonical-src="https://user images.githubusercontent.com/70631304/93771850-572ce580-fc1e-11ea-95c1-ba8ba598a745.png" width="600" height="948" /> <img src="https://user-images.githubusercontent.com/70631304/93771718-2cdb2800-fc1e-11ea-9c49-06cc5ed37034.png
" data-canonical-src="https://user-images.githubusercontent.com/70631304/93771718-2cdb2800-fc1e-11ea-9c49-06cc5ed37034.png" width="600" height="948" />


### Distance Measuring to Water

<img src="https://user-images.githubusercontent.com/70631304/93771178-72e3bc00-fc1d-11ea-9805-d3ba38136bf4.jpeg" data-canonical-src="https://user-images.githubusercontent.com/70631304/93771178-72e3bc00-fc1d-11ea-9805-d3ba38136bf4.jpeg" width="400" height="532" />

<img src="https://user-images.githubusercontent.com/70631304/93893760-4d72b300-fcee-11ea-90cf-49ef9cf3190d.png" data-canonical-src="https://user-images.githubusercontent.com/70631304/93893760-4d72b300-fcee-11ea-90cf-49ef9cf3190d.png" width="600" height="630" />

<img src="https://user-images.githubusercontent.com/70631304/93893672-3207a800-fcee-11ea-8619-63a0600e8dd5.png" data-canonical-src="https://user-images.githubusercontent.com/70631304/93893672-3207a800-fcee-11ea-8619-63a0600e8dd5.png" width="600" height="630" />

### Influence of Temperature
 
### Time Drift
Table 1.: Results with Arduino Nano
| t<sub>L</sub> [d] | Δt [s] |
| ------------- | ------------- |
| 0.5  | 850  |
| 1.0  | 1709  |
| 1.5  | 2616  |

Table 2.: Results with real time clock (RTC)
| t<sub>L</sub> [d] | Δt [s] |
| ------------- | ------------- |
| 4.1  | ~1 |


### Quality
| Nr. | t<sub>m,mittel</sub> [µs] | σ<sub>t</sub> [µs] |
| ------------- | ------------- | ------------- |
| 1  | 1664  | 11  |
| 2  | 1666  | 12  |
| 3  | 1641  | 13  |
| 4  | 1657  | 8  |
| 5  | 1664  | 15  |
| 6  | 1629  | 32  |
| 7 | 1666  | 13  |
| 8 | 1664  | 6  |


### Field Test

<img src="https://user-images.githubusercontent.com/70631304/93893222-aee65200-fced-11ea-8526-3ce377d1ae7a.jpg" data-canonical-src="https://user-images.githubusercontent.com/70631304/93893222-aee65200-fced-11ea-8526-3ce377d1ae7a.jpg" width="400" height="408" />


<img src="https://user-images.githubusercontent.com/70631304/93892030-5f535680-fcec-11ea-96b9-2ac441b0b8d1.png" data-canonical-src="https://user-images.githubusercontent.com/70631304/93892030-5f535680-fcec-11ea-96b9-2ac441b0b8d1.png" width="600" height="318" />

## Summary