# Pinball Paddles ECE484 

## Table of Contents 
1. [Resources Used ](https://github.com/apathybc/Project484/wiki#:~:text=Pinball%20Paddles%20ECE484-,Resources%20Used,-Components%20of%20the)
2. [Components of the Circuit](https://github.com/apathybc/Project484/wiki#:~:text=Resources%20Used-,Components%20of%20the%20Circuit,-Picture%20of%20the)
3. [Picture of the Circuit ](https://github.com/apathybc/Project484/wiki#:~:text=of%20the%20Circuit-,Picture%20of%20the%20Circuit,-How%20it%20Works)
4. [How it Works](https://github.com/apathybc/Project484/wiki#:~:text=of%20the%20Circuit-,How%20it%20Works,-Video%20Demonstration)
5. [Video Demonstration ](https://github.com/apathybc/Project484/wiki#:~:text=How%20it%20Works-,Video%20Demonstration,-Add%20a%20custom)

## Resources Used 
During my approach on trying to figure out how to properly use the solenoids, I did extensive research online. The best help I got was from this [video](https://www.youtube.com/watch?v=nwVRMU9grSI). This video demonstrated how to connect the solenoid to the breadboard and Arduino Uno. This video was very detrimental in my approach as not only did it show me how to do everything, but it also provided me with a list of the proper components that I needed to buy. 

## Components of the Circuit 
Two 12V/2A/20N [Solenoid ](https://www.amazon.com/Fielect-Solenoid-Electromagnet-Linear-JF-0826B-12V/dp/B07Z4GDH31/ref=sr_1_2?dib=eyJ2IjoiMSJ9.CDOpjQw6VkBFoClT8MA_5whHDG-DX4FrO6q75oPOTh9Y9yc4p3qK8gsR7H7Sl_k61XQSGO4wfB7MgV6aPEzyNmjV1AsMuMTJ9rUFUoOSenSaSd90hB0Z6k3ZXN4ZlcasFdQ6Lom0mtrDDOysAud7TviXDX2YTKWmonR4vWZKFKLSMs_wdAuHEySYhp9K0Pczu1Ui19afIl_Jxpju56hb00yixKn6ercM1jNZZ0xrbLbMm6tdJFP9jOlqDCyWzSxCNK40WiwdxirDdUghBsz6EnzFh6lWrqCBC05iCMh488E.36pQusQG5FsPYWCncY38B8ihsFZziWEBgDZrdGzEGm8&dib_tag=se&keywords=JF-0826B&linkCode=sl2&linkId=ce96937424eebe0c142d60bd007c2b26&qid=1715529114&sr=8-2)
<br>
![](https://github.com/apathybc/Project484/blob/main/IMG_2076.jpeg)
<br> 
<br>
1N4007 [Diode](https://www.amazon.com/Projects-General-Purpose-Silicon-Rectifiers/dp/B08KFL5WZ6?source=ps-sl-shoppingads-lpcontext&ref_=fplfs&psc=1&smid=AODFMOUHD0RRM)
<br> 
<br>
12V/2A [Power Supply ](https://www.amazon.com/ALITOVE-Adapter-Converter-Transformer-3-5x1-35/dp/B09SD3FPK6/ref=sr_1_1?crid=25T9VKSZW2LRO&dib=eyJ2IjoiMSJ9.euwXcGI1S8wFQFMg0H5rT-n0HMJlAAeL7CUIrGnT3XVSLUE-fzJuVCO6at_maiHVfAnwuL9nYED7zjF0SCoRmtwlbZFGTe7FdnALGLzJoDeKBJ-fY4mkBIIymbaUHoaxW7Dm2edF0dzZhh35N4_xgeIeLCoxavGNFZg6URF01r8fuSV3ycI5auBJhnSSSvqJjnXIgmSPvpNPfnzDDhUDBCT5WYGCRlBsYNdHahALVd4.tkybEWbFN_WW_uKXYoE0MjEN90B8KjaW8_BKJAz0Uqw&dib_tag=se&keywords=Alitove%2B12V%2B2A%2Bpower%2Bsupply&qid=1715530018&sprefix=alitove%2B12v%2B2a%2Bpower%2Bsupply%2Caps%2C191&sr=8-1&th=1)
<br> 
<br>
[Transistor](https://www.amazon.com/10PCS-Original-Genuine-JR150N03P-Transistor/dp/B0CNR53HLC) and 2.2K Ohm Resistor or 2 100 Ohm Resistors and 1 2K Ohm [Resistor](https://www.amazon.com/BOJACK-Values-Resistor-Resistors-Assortment/dp/B08FD1XVL6/ref=sr_1_3?crid=3FAMZRB7X6GHM&dib=eyJ2IjoiMSJ9.HDBbky-6Kjku9CW9EH5ql0YBo-AoR6_4cm7K0FAWXSHKF1xjSpjS2VTQJHMVZR8fHEwq2QCLEAAOTQeUuM90pHf9APUZ5RcXeXPV8Jde5-zrhF8n4zz86pY227MFHu_BpCiXsQWHElYEgOXcYuVh5xcFR2iR1cz6dItEDKRDpksdcxnh8LiU8rEhteJnQGA8-dGb41HdUXRFoKvl3sPEyRjXJoG4Tj4wiAF-C6EGeUg.Zz5CI0A_fIOViBH1jRfTmjp1vP3z0rkOZJNOhMPzWCw&dib_tag=se&keywords=resistors+kit&qid=1715530437&sprefix=resistors+kit+%2Caps%2C122&sr=8-3)
<br>
<br>
Arduino Uno [Rev3](https://www.amazon.com/Arduino-A000066-ARDUINO-UNO-R3/dp/B008GRTSV6/ref=sr_1_3?crid=2HZ20TS5P7E1C&dib=eyJ2IjoiMSJ9.XbKE6b0NGJdls38suMJhLXJd6g6Vup0nHHmmYI4Zo9rRaTJjfJhh9u9oYVUHTxDJdG8N9is8TTwxW20GIE8Lc82-QU1QOvlf-FHuWoHAXq2h5bPAeYHEq4SgaMmUzWoBPHg8MjN0MZKVPWdhkuQxHUtheCVWF9n5Lw_Q-911zFvUXHqaPKLRBYYRm5c8I3FXOuk8JRCsInUIPiveU0-aBrR34Vanez2Y3cWIrM4SaDo.2FHQkSG6sKcghQXxeWkQeK4d0tJNHP1nftRtmDtwrvs&dib_tag=se&keywords=Arduino+Uno&qid=1715530581&sprefix=arduino+uno+%2Caps%2C122&sr=8-3)

## Picture of the Circuit 
Below is an image of how to setup the solenoid with the proper pins, the only missing component is our 12V power supply which connect on the cable jack of the Arduino and uses the the Vin port of the Arduino to deliver power to the solenoid.
<br>
<br>
![](https://github.com/apathybc/Project484/blob/main/IMG_1712.jpeg)

## How it Works 
I struggled with my task of the paddles and did not electrify them, but I will describe the process of how to do so and show what I used instead. Essentially, after setting up the circuit, it is then time to attach it to the pinball machine. This is where I struggled and could not properly electrify them on the pinball machine. However, there are multiple ways you can do this below I have attached an image of a 3D printed solenoid holder that I found online. This holder works when solenoid is active (HIGH) it pushes the paddle upwards to hit the pinball. More information about this can be found [here.](https://fdproj.wordpress.com/2016/10/10/diy-pinball-solenoids/) ![](https://fdproj.files.wordpress.com/2016/04/arduino-pinball-solenoid-testing-no-text.jpg)
<br>
<br> 
Now I will show what I actually did for the paddles because I could not implement them properly. After failing, I just resorted to using the cardboard paddles that came with the original pinball machine. These paddles used a rubber band system where when the side paddle buttons are pushed in, the paddles push up to hit the pinball. Below is a picture of the cardboard paddles that I used with a little design on them. ![](https://github.com/apathybc/Project484/blob/main/IMG_2056.jpeg)

## Video Demonstration
Here is a [link](https://www.youtube.com/shorts/9jrbsHquFu4) to our demo, where you can see the paddles in use!