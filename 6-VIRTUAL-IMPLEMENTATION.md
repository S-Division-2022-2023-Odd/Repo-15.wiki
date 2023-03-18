 ## 6.1 3-D MODEL

# Base
![Screenshot_20230124_125642](https://user-images.githubusercontent.com/121287833/214236355-87cb2106-5848-49b3-9153-cca0d3870123.png)
# Link 
![Screenshot_20230124_125603](https://user-images.githubusercontent.com/121287833/214236598-622499fc-e33e-42a8-922f-b7fa11a430d4.png)
![Screenshot_20230124_125751](https://user-images.githubusercontent.com/121287833/214236822-44f588ec-12fe-4b5d-b29e-ffa75180de10.png)
# Tilak appling machine
![Screenshot_20230124_125858](https://user-images.githubusercontent.com/121287833/214236915-d72b21b3-ac80-44a5-b134-193860b503b0.png)
# Roller
![Screenshot_20230124_130343](https://user-images.githubusercontent.com/120150988/214235890-f06ed13c-618a-40a3-9589-0db6b42f8e60.png)
![image](https://user-images.githubusercontent.com/121287833/216513777-df3fb142-f1dc-4a83-ae7e-7e416b25d2c8.png)

# final prototype
 ![Screenshot_20230131_233445](https://user-images.githubusercontent.com/121287833/215845666-6a4e55ae-165b-4dfc-9171-0b43f494f6d6.png)

## 6.2 CIRCUIT DIAGRAM

# [IMAGE]
![Screenshot_20230122_154102](https://user-images.githubusercontent.com/121287833/214237915-45316657-3efa-4860-9e2f-8996a9366473.png)

## 6.3 FLOW CHART

# [IMAGE]
![Screenshot_20230122_210949](https://user-images.githubusercontent.com/121287833/214238206-6ebf45a6-4bf5-4c14-b40a-136bafcbb708.png)




## 6.4 BILL OF MATERIALS
| SL.NO | Part Name |Material of the part | Description | Quantity Required | Fabrication process if needed |
 |------ | ---------- | ---------- | ------------- | ---------- | ------- | 
 | 01 | DC motor |  |12v,30rpm  | 01 |   |
 | 02 | IR Sensor | |     |  02  |  | 
 | 03 | Arduino Mega  | | AT2560  | 01  |   |
 | 04 |	2 channel relay module | |	Tough, High Strength (40cm*25cm*20cm)	| 01 | 	Cutting and Bending |
 | 05 |	Adaptor	 | | 12v and 5v adaptor | 02 |  | 
 | 06 | Simple Crack Mechanism| Acrylic sheets |  | 01 | Cutting and Bending |
 | 07 | Nut and Bolt | | 3mm  | 15 |  |
 | 08 | Jumper wires | | female to female and male to male| 10 and 10 |  |
 | 09 | Single strand Wires red yellow and black | |  |  20 cm each	|  |
 | 10 | Bread Board | | | 01 |  |
 | 11 | links| Acrylic sheets  | | 06 | |
 | 12 | link 1|  Acrylic sheets  | 180 * 20 * 3 (mm) | 04 | |
 | 13 | link 2|  Acrylic sheets | 30 * 20 * 3 (mm) | 01 | |
 | 14 | link 3|  Acrylic sheets | 250 * 20 * 3 (mm) | 01 | |
 | 15 | tilak applier |  Acrylic sheets | | 01 | | 
 | 16 | Tilak Container | Acrylic sheets  |  Square (4cm*4cm*4cm) | 02 | Cutting and bending  |
 | 17 | aluminum stand | aluminum c clamp | 180 * 5 * 3 | 01 |  |
 | 18 | aluminum stand | aluminum c clamp | 160 * 3 * 3 | 02 |  |
 | 19 | aluminum stand | aluminum c clamp | 120 * 5 * 3 | 01 |  |
 | 20 | L Clamps | |    | 15 |  |
 | 21 | LED lights | |  Red color  | 01 |   | 
 | 22 | Conveyor belt | Rubber Sheet |  34cm long and 6cm width with high strength and rough surface | 01 | stitching | 
 | 23 | Stamp Design | | Krishna Tilak    | 01 |    |
 | 24 | Tilak | |  Color-Red, Orange | 200ml |  |
 | 25 | Base of the system | Foam Sheet | 40cm*10cm Thickness 10mm | 1 | Cutting |
# 6.5 mechanism and resource specification
 ### For course project 2DC geared motor is required 
One for conveyor belt
One for tilak applying machine
Required R.P.M for DC motor of Tilak machine
Torque= force × perpendicular distance (kg-cm)
##   Dimensions of 3cm link

Length 3cm

Height 2cm

Width 0.3cm

Volume=2.68

##  Dimensions of 18cm link

Length 18cm

Height 2cm

Width 0.3cm

Volume=11.46

##  Dimensions of 25cm link

Length 25cm

Height 2cm

Width 0.3cm

Volume=15.55

Dimensions of Tilak applier
Volume=25.94
## Calculations
Torque=force × perpendicular distance

Mass= distance × volume

Density of acrylic sheet is 1200

Total volume= 2.68+11.46×4+25.94
=89.73

Mass=1200×89.73
    =0.107676kg

T= F × R 
 = 0.107676×9800×0.27
 =26.6~ (26r)
 =28 * 1.2
 =31.2kg-cm ~ (30rpm)

Then the speed required motor is 30rpm


## calculation for tilak moving system



Dimensions for belt system

Length=20cm, width=0.5mm, height=5cm

Volume of belt system=700cm^3

Dimensions for tilak container 

Edge=2.5cm

Volume of Tilak container=15.62cm^3



Total volume=715.62cm^3

Density of acrylic sheet=0.00118kg/cm^3

Mass=density*volume

Mass=0.00118* 715.62

Mass=0.8444kg


Force=mass* acceleration due to gravity 

Force=0.8334*9.8

Force=8.2757N


Torque=force* perpendicular distance *co-efficient factor 

Torque=8.167* 0.2* 1.2

Torque= 1.9kg-cm (~2)

Then the speed of the required motor is 60rpm


<html>
<body>
<!--StartFragment--><h1 style="box-sizing: border-box; font-size: 2em; margin: 24px 0px 16px; font-weight: var(--base-text-weight-semibold, 600); line-height: 1.25; padding-bottom: 0.3em; border-bottom: 1px solid var(--color-border-muted); color: rgb(36, 41, 47); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">BATTERY SIZING</h1>

Sl.no | Components | Quantities | Operating voltage | Operating current of each component | Total current
-- | -- | -- | -- | -- | --
01 | DC geared motors | 2 | 12V | 300mA | 300×2= 600mA
02 | Arduino mega 2560 | 1 | 5V | 100mA | 100x1=100mA
03 | LED lighting | 3 | 3.6v | 30mA | 30x3=90mA
04 | IR sensor | 2 | 3.3v | 20mA | 20x2=40mA
<!--EndFragment-->
</body>
</html>
<html>
<body>
<!--StartFragment-->

12V | 5V
-- | --
600mA = 0.6A | 230mA = 0.23A

<!--EndFragment-->
</body>
</html>

**Factor of safety = 2**



 

