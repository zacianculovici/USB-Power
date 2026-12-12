# *USBPower*

<p align="center">
  <img src="./logo.svg" alt="USBPower Logo" width="420" />
</p>

## Inspiration
This project was inspired by the difficulty to have simple 12v power for lots of projects. I have multiple kits and designs that need 12v, and this means I need to use a chunky benchtop power supply to get them working. I decided that it would be simple, fun and useful to make an easy-to-use USB-C PD 12v power supply on a tiny 10x17mm PCB. While these are publically available, I also thought it would be a good test of my skills and a fun project to do. 

## Files
* [Gerbers](./PCB/production/USBPower-gerbers.zip)
* [3D Model (STEP)](./PCB/production/Board.step)
* [3D Model (STL)](./PCB/production/Board.stl)
* [Full BOM](./BOM.csv)
* [KiCAD File](./PCB/USBPower.kicad_pro)

## PCB
The PCB is very simple, with the CH221K IC doing most of the work. It basically negotiates with a USB-C PD (Power Delivery) supply for 12v, and the VBUS line goes directly to output (meaning that on a normal USB-C cable, you would just have 5v output). 

![Schematic](https://cdn.hackclub.com/01a26970-041d-7a75-b3aa-633341549b54/paste-1797065275007.png)

![PCB](https://cdn.hackclub.com/01a26970-5019-7485-88aa-7b06e775df58/paste-1797065295603.png)

![3D PCB](https://cdn.hackclub.com/01a26970-9f02-7a89-ab63-3c44e9ff36f3/paste-1797065314882.png)

## BOM
This project is just a PCB, so it only includes a few components:
* USB-C Connector
* CH221K USB-C voltage communication IC
* Resistors and capacitors (47&ohm; for 12v)

### Here is the full BOM:

|Part    |Type    |Quantity|Unit price (USD)|Line total (USD)|Link                                                        |Vendor                     |Funding|Notes|Qty Needed|Value                |LCSC     |
|--------|--------|--------|----------------|----------------|------------------------------------------------------------|---------------------------|-------|-----|----------|---------------------|---------|
|C1      |Part    |2       |0.01            |0.02            |https://jlcpcb.com/parts/componentSearch?searchTxt=C52923   |JLCPCB Parts               |Grant  |     |2         |1uF                  |C52923   |
|Q1      |Part    |5       |1.52            |7.62            |https://jlcpcb.com/parts/componentSearch?searchTxt=C5125736 |JLCPCB Parts               |Grant  |     |2         |CH221K               |C5125736 |
|R1      |Part    |2       |0.00            |0.01            |https://jlcpcb.com/parts/componentSearch?searchTxt=C11702   |JLCPCB Parts               |Grant  |     |2         |1k                   |C11702   |
|R2,R3   |Part    |4       |0.00            |0.01            |https://jlcpcb.com/parts/componentSearch?searchTxt=C25905   |JLCPCB Parts               |Grant  |     |4         |5.1k                 |C25905   |
|R4      |Part    |2       |0.00            |0.01            |https://jlcpcb.com/parts/componentSearch?searchTxt=C23182   |JLCPCB Parts               |Grant  |     |2         |47R                  |C23182   |
|USB1    |Part    |2       |0.06            |0.11            |https://jlcpcb.com/parts/componentSearch?searchTxt=C55072612|JLCPCB Parts               |Grant  |     |2         |CAX-TYPE-C-6PBS-IR6.8|C55072612|
|PCB     |PCB     |5       |0.40            |2.00            |https://jlcpcb.com                                          |JLCPCB                     |Grant  |     |1         |-                   |-       |
|Assembly|Part    |1       |10.77           |10.77           |https://jlcpcb.com/pcb-assembly                             |JLCPCB                     |Grant  |     |1         |-                   |-       |
|Shipping|Shipping|1       |1.50            |1.50            |                                                            |Global Standard Direct Line|Grant  |     |1         |-                   |-       |
|Total   |        |        |                |22.05           |                                                            |                           |       |     |          |                     |         |


## Credits
This project was done *almost* entirely by me, and the **only** AI use was a quick check at the start on basics, some checks for whether components I chose were correct (JLCPCB parts lib is *confusing!*), and the cool logo I decided to add. I did the schematic, PCB layout and routing myself, mostly from datasheets. 

---
<sup><sub>&copy; Zac Ianculovici - 2026 | [Contact](mailto:zachary.ianculovici@gmail.com) | [Slack](https://hackclub.enterprise.slack.com/team/U0BMLT1CFB3)</sub></sup>
