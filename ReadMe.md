# How to Make a PCB Using Laser Engraving and KiCad

In this article, I explain step by step how to design a PCB using **KiCad** and turn that design into a physical printed circuit board using the **laser engraving** method. The process is covered with practical tips, from design and laser settings to engraving and final inspection.

---

## 📌 Table of Contents

1. Overview and Purpose
    
2. Required Materials and Tools
    
3. Circuit Assembly and Design with KiCad
    
4. Exporting Output from KiCad for Laser
    
5. Laser Software and Settings
    
6. PCB Engraving and Etching with Laser
    
7. Cleaning, Drilling, and Preparation for Soldering
    
8. Common Mistakes and Tips
    
9. Conclusion and Recommendations
    

---

## 1️⃣ Overview and Purpose

I prefer this method especially for **rapid prototyping**, **single-layer PCBs**, and **low-cost production in workshop environments**. Compared to the traditional iron-transfer method with chemicals, laser engraving provides cleaner and more repeatable results.

![Final PCB](Images/PCB_Son_Hali.gif)

---

## 2️⃣ Required Materials and Tools

### Hardware

- Laser engraving machine (CO₂ or diode laser) → _I used a CO₂ laser in this project_
    
- Copper-clad board (copper plate)
    
- Matte black spray paint **(optional but recommended)**
    
- Mini drill / PCB drill bits → _I used a Dremel_
    

### Software

- **KiCad (v8 / v9)**
    
- **LaserCAD**
    

---

## 3️⃣ Circuit Assembly and Design with KiCad

Before starting the PCB design, it is very important to **assemble the circuit on a breadboard and make sure it works properly**. This helps prevent design errors during the PCB manufacturing stage.

![Working Breadboard Circuit](Images/Breadboard_Devre.gif)

Using the working circuit as a reference, we draw the schematic. For those familiar with ISIS/ARES, this step will feel quite familiar. I used **KiCad** for this project.

![KiCad Schematic](Images/Kicad_Schematic.png)

Then we move to the PCB Editor (equivalent to ARES) and complete the component placement and routing.

![KiCad PCB](Images/Kicad_PCB.png)

⚠️ **Important Note:**  
Since engraving is done on the bottom side of the PCB, you must either design the board on the **B.Cu (Bottom Copper)** layer or apply the **Mirror** option when exporting the output.

In my first attempt, I used a **0.2 mm trace width**, but after 2–3 soldering and desoldering operations, I observed that the traces started to lift. Therefore, I updated the design as follows:

- Trace width: **1 mm**
    
- Clearance (trace spacing): **0.6 mm**
    

This resulted in a much more robust and practical PCB.

---

## 4️⃣ Exporting Output from KiCad for Laser

### Step-by-Step PDF Export

1. PCB Editor → `File > Plot`
    
2. Format: **PDF**
    
3. Layers:
    
    - `B.Cu (Negative)`
        
    - or `F.Cu (Mirror + Negative)`
        

![Plot Settings](Images/Plot_Alma.png)

Next, we convert the PDF file to PNG format. This can be done using online tools or a small Python script.

I personally use **Inkscape** to scale the design and precisely adjust the empty margins around the PCB before exporting it as a PNG.

![PNG Output](Images/PNG_Goruntusu.png)

---

## 5️⃣ Laser Software and Settings

### Example Laser Settings (CO₂)

|Parameter|Value|
|---|---|
|Power|70%|
|Speed|250 mm/min|

For laser cutting services, I preferred **MakerAVM**. I was able to receive the PCB by hand on the same day.

👉 To get a price quote:  
[https://makeravm.com/3d-baski-ve-lazer-kesim-aninda-fiyat-al/](https://makeravm.com/3d-baski-ve-lazer-kesim-aninda-fiyat-al/)

![Laser Process](Images/Lazer_Goruntusu.gif)

---

## 6️⃣ PCB Engraving and Etching with Laser

First, we completely paint the copper plate with **matte black spray paint**. After the paint dries, the laser engraving process is started.

Once engraving is complete, the PCB is placed into the etching solution. I used a **1:1 mixture of hydrochloric acid (muriatic acid) and hydrogen peroxide**.

⚠️ **SAFETY WARNING:**  
This mixture is extremely dangerous. It must be used outdoors or in a well-ventilated area. Gloves and safety goggles are absolutely mandatory.

![Etching Process](Images/Erime_Goruntusu.gif)

---

## 7️⃣ Cleaning, Drilling, and Preparation for Soldering

- Remaining paint and oxides are removed (_I used sandpaper_)
    
- Short-circuit check is performed with a multimeter
    
- Drilling (0.8–1 mm bits) → _I used a 0.8 mm bit with a Dremel_
    

![Before and After Sanding](Images/Zimpara_Goruntusu.jpeg)

---

## 8️⃣ Common Mistakes and Tips

❌ Exporting PDF without Mirror or Negative  
❌ Using very thin traces and clearances  
❌ Setting laser power too high and burning the copper  
❌ PNG file not opening in LaserCAD

➡️ **Tip:** Make sure the file name does not contain Turkish characters. If the problem persists, try a different PDF-to-PNG conversion tool.

✅ Test with a small PCB in the first attempts  
✅ Keep trace width at least 0.4–0.5 mm

---

## 9️⃣ Conclusion and Recommendations

With this method, it is possible to produce **fast, clean, and repeatable** PCB prototypes. Although it is not suitable for mass production, it is highly efficient for R&D and hobby projects.


---

## Hardware

This folder contains the **LDR + NE555 based experimental PCB** files used during testing.  
With this circuit, a **servo motor (SG90) can be driven based on light intensity**.

The files can be used as follows:

- **LDR ne555 acılan pencere.kicad_pro**  
  → Project file, opens the project in KiCad.

- **LDR ne555 acılan pencere.kicad_sch**  
  → Opens the schematic file of the circuit.

- **LDR ne555 acılan pencere.kicad_pcb**  
  → Opens the PCB layout file.

- **LDR ne555 acılan pencere-F_Cu.pdf**  
  → PDF output file used for PCB manufacturing.

- **LDR ne555 acılan pencere-F_Cu.png**  
  → PNG image used for laser engraving/cutting.

This design is provided **for experimental and educational purposes only**.  
Feel free to inspect, modify, and use it for testing in your own projects.


---

**Author:** Salih Tekin Ayvacı  
Electrical & Electronics Engineer

📩 For questions:  
📱 WhatsApp: +90 530 733 30 13  
🔗 GitHub: [https://github.com/SalihAyvaci21](https://github.com/SalihAyvaci21)  
🔗 LinkedIn: [https://www.linkedin.com/in/salih-tekin-ayvaci/](https://www.linkedin.com/in/salih-tekin-ayvaci/)"# Lazer-le-Bask-Devre-Kart-PCB-Yap-m-" 
"# Lazer-le-Bask-Devre-Kart-PCB-Yap-m-" 
