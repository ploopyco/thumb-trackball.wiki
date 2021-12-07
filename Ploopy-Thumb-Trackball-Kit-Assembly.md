# BEFORE YOU DO ANYTHING, READ THIS FIRST.

**Do not flash new firmware until you've verified that the electronics are all working.**

Finish building the trackball, plug it in, and use the stock firmware for about five minutes. Verify the buttons are all clicking. Verify that the cursor is moving. Verify that the scroll wheel works. Unplug the trackball, hold the "forward" button (the button closest to the USB port), plug it in, let go of the "forward" button, and verify that the trackball is in "bootloader" mode (the cursor won't be moving).

Once you've verified that it all works, you can flash new firmware.

## Main Instructions

![enter image description here](https://lh3.googleusercontent.com/pw/AM-JKLX6y6kfSydgQLM4SOkchoZPLuj5J3T633_TZHaW1xbUKlmO7sn2nfZk6D2rN2DZAhd8VZJwt1YlClxfhORWPrs4sloWpRtW8ldCtQxk3HUE-vX0emg2FMdoilQa2V-E3huBVYqE9xugXmW8NUm5RNf2=w1163-h775-no?authuser=0)
In this section, you'll go over how to build a Thumb Trackball from the official Ploopy Thumb Trackball kit.

Note that some of these pictures were taken at different times, so they may show a bit of inconsistency in between steps.

## Step 0: A note on driving screws

During this assembly process, you will have to insert and drive screws. The screws are driven into plastic, and plastic is fairly soft.

The screws that are shipped with this kit grip plastic **very firmly**, which is good, but if the screws are driven too hard, they will cause the plastic to separate.

So, whenever you drive screws during this assembly, go slowly, and go gently. When you feel significant resistance, **stop**.

## Step 1: Get the necessary tools

![all tools](https://lh3.googleusercontent.com/pw/ACtC-3eKUqi_BjdcoJRlIiCtS0rxfiG9A3lCX8538aebNqQPccqBAioWTrmFEinRKAGVO0FNtpuwiR8vW0Ux6MPnLEe0OVpoppkdxLsX9M9iJcIh5tRhFcuQjpzP84skAn2yffFP1vID-sIKFg-YZX0lwRPI=s801-no?authuser=0)

- A #1 Phillips head screwdriver (or similar; you're looking for quite a small screwdriver here)
- Soldering iron
- Solder

A hammer would be useful, but it is not absolutely necessary.

## Step 2: Remove support material from 3D-printed parts

The Top has support material that must be removed prior to assembly.

"Support material" is more hollow than the structural plastic. You'll have to remove it before you continue with the assembly.

Most of the time, it can be removed using your fingers. If you find a bit of support material is not coming off, use a pair of pliers or tweezers to remove it. Be careful not to damage the parts as you remove the support material.

## Step 3: Prepare the PCB for soldering

![enter image description here](https://lh3.googleusercontent.com/pw/AM-JKLWZ5_2spHuzjjVjddekpC580Vb7oObMuGuQc9Iw3xKBdtFRlgN8Gvv3I_sb9TkNlDHXtZMQSsL8GNr2F8tlL0COHIx_VBLxi-pxhaJ7_Ywu9esZm96sREV6IQOn-mw0tT5wqK7YOdOhNllR6E2J7Edp=w1163-h775-no?authuser=0)

Prepare the following components:

- Printed circuit board
- PMW-3360 chip
- PMW-3360 optic

The PMW-3360 chip will come in a small piece of foam. Go ahead and remove it now.


## STOP! Read the next step fully before continuing.

## Step 4: Solder PMW-3360 sensor to printed circuit board

![enter image description here](https://lh3.googleusercontent.com/pw/AM-JKLXz76zSEUhvos0w_kEso1UwVr0Xhg9cuMlFHFUsodefMWlr1Ej0Rf1XrGfSWProIvqXkYu0Kwb-HNSuBtnD1hoBaNZLqX41jHsgjhvE3gfRjpi17_k7baXNKCgF44tBnrrc1E_PhDF9xabrmWALLTKr=w1163-h775-no?authuser=0)

Before soldering:
- **MAKE SURE THAT THE PMW-3360 IS ORIENTED CORRECTLY BEFORE YOU SOLDER IT!** This is a really easy step to mess up, so *CHECK IT TWICE!*
- See the photo for clarification. Note the orientation of the text on the chip, as well as the pattern of dots on the chip. Also note the "1" on the printed circuit board.
- Once you are absolutely sure that you have oriented the PMW-3360 correctly, solder it down.
- The sensor must be flat down as far as it can possibly slide into the holes before soldering. Don't let it "float" while you're soldering the first pin down.

## Step 5: Remove the tab of kapton tape on the PMW-3360

![enter image description here](https://lh3.googleusercontent.com/pw/AM-JKLX8z7rY0qBQxMvbE1og1wsSnOPJXDoYxp2PD_oQ-zjUcD2Bx4J5YwUKgtvjnKd6iqlcttM28SZGnClviDP_6KsIwHCfFxylev-TJhUt2vZXH-zlVjpjdgNmr7TV-udLdj_bFgqvsd0R7w30DuLi2YTo=w1163-h775-no?authuser=0)
- Try to do this in a dust-free environment.
- Check your solder joints during this step to ensure that they are good.

## Step 6: Attach the optic to the PMW-3360

![enter image description here](https://lh3.googleusercontent.com/pw/AM-JKLWYGDj-kG1WAH60ptYbekXrjJ9fEwhLUo29fAu7cBIWlDkxXIpCzVGHUzFDyiYjPlz7RXFW8wbdED7K4cn17DvuZ3lUCvTLC8lXUFRcrf71cjzckSOQGfiL19ZtMzed2yIUd3v_xxdkUYP1M_9w05ya=w1163-h775-no?authuser=0)

- Orient the optic correctly before insertion. It should **NOT** require any force to insert fully; if it does, remove it and check the orientation before trying again.
- *This isn't necessary*, but if you want, you can permanently attach the optic to the sensor. To do so, set your soldering iron's temperature to around 500F or 260C. Find the small posts that are poking through the PMW-3360 chip. Using the flat side of your soldering iron, squish them flat. You're trying to make them bow out (kind of like a mushroom) so that the optic stays in place.
- If you don't attach the optic to the sensor, it's not a big deal. It might pop out during the assembly, but once everything is assembled, it is held in place and won't move.

## Step 7: Remove the small tab in the PCB

![enter image description here](https://lh3.googleusercontent.com/pw/AM-JKLUy9sqPTTtTUGZCThlPDDAbSNeJyO7JIeWuvX8V99bJsTOFt0ANCasR8mLemPGoyHOSzJvDZnN3Rh55lGtmAuiSBEOEvWEmwAkf_I_VVy_8VfreFyhfw_UneCQ8fe8_UkS5AvaGyyOOeKtYXbAIMwxl=w1163-h775-no?authuser=0)
- You can use a pair of pliers to remove the tab.
- Alternatively, gently bend the PCB with your fingers close to the tab; the tab should snap off.
- Be careful! These sorts of tabs will cause little bits of fiberglass to go everywhere. These bits of fiberglass are very hard to see, but they are not good for you. Try removing the tab while holding the PCB over a garbage can.
- Once the tab is removed, the PCB will be quite flexible. Do not flex the PCB unnecessarily; store it somewhere carefully so that it is mostly flat.

## Step 8: Prepare the Base

![enter image description here](https://lh3.googleusercontent.com/pw/AM-JKLW6dwhc6W5WDK3TsrNf-dt2I2jldobkzI6xf3LAvxOXSXgH2GuknNtMLJEyxMuj9h_5G6HsIYrkp8yq5z4rRSrM5-GwWeKvEL8cZWztPfrEPIVnawTSXnvm5JLKMfy8Qg3U6EBqxbViXRL-3RGG63wU=w1163-h775-no?authuser=0)
Prepare the following components:

- Base
- PCB (with PMW-3360 soldered)
- Scroll Wheel
- O-ring x2
- Scroll Wheel Holder
- Scroll Wheel Spring
- 3mm x 18mm metal dowel pin
- Screw x3

## Step 9: Assemble the Scroll Wheel

![enter image description here](https://lh3.googleusercontent.com/pw/AM-JKLXJ357D5z2vnGE3tNR3oN7vjlpUzFlHgN4fIMWiA5LlAaEHJkdQhlS85gFGTbQzmnjsy9U1ndKZdvJ-4A4meSR0-960fk16pNerLS1HG9b7n4ix3CAdokFmJ-zm2vbwdcs8FDng4lpx_ybVie3q2fCF=w1163-h775-no?authuser=0)
- Place the O-rings onto the Scroll Wheel. The O-rings are very strong and should not break during this step, even if you're quite rough with them.
- *Check for stringing inside the Scroll Wheel's holes.* "Stringing" is when a 3D-printer deposits extra, stringy plastic during a print. The holes have to be quite clear in order to function correctly. If you see any stringing inside the Scroll Wheel holes, use a toothpick or a pair of tweezers to scoop the excess plastic out.

## Step 10: Move Scroll Wheel to correct position on metal dowel pin

![enter image description here](https://lh3.googleusercontent.com/pw/AM-JKLXz0C3boyUldfz8AylX2UDh3jXYIBHDdds8C6hr03UURSfkE8-D3SgVhU-CuYYk2ICiXv3IUDxvb5kFhuG11BtI0l6_XdOlcueW_NoH_1QGxk63WRbT_-hWz-O7CKmzNPyxVGQgttb6SScz6hCC34nl=w1163-h775-no?authuser=0)
- You'll need to use the Scroll Wheel Holder and the Scroll Wheel Spring for this step.
- Slide the Scroll Wheel into the Scroll Wheel Holder and the Scroll Wheel Spring.
- Seat the Scroll Wheel in the center of the Scroll Wheel Holder and the Scroll Wheel Spring.
- After you're finished, put the Scroll Wheel and Scroll Wheel Spring to the side for now.

## Step 11: Insert the Scroll Wheel Holder into the Base

![enter image description here](https://lh3.googleusercontent.com/pw/AM-JKLUDRBsjqLsUX3bAnBhQOOai6DL9zl7ZZn9wQ6ERyd4oIOg92rLKLpvsVE8PS8xv8_RpnxkGaAPhzQzy8oOi6aazxcg4w41OdV74LUV6m5hjJ8jRdxotv3r8p8DCql3OJOmoVe8I7SC9NptTo77NJ7Si=w1163-h775-no?authuser=0)
## Step 12: Clamp the Scroll Wheel to the printed circuit board

![enter image description here](https://lh3.googleusercontent.com/pw/AM-JKLX47MoNDoE-L9WBv_3hCJollGr-TRGyQXA0llwjo5LLM6Wd985JAX54AQ7shqyhQ0MmC9g88FMIu41t97iByMUImQxoFOAG7Pkmx3J5gNkuREvhp6ptmIH77hy-A0fIfgSxXOIcMGaIcMBnv2wvMeTd=w1163-h775-no?authuser=0)
- Manoeuvre the Scroll Wheel Spring through the hole in the middle of the PCB.
- Slide the scroll wheel spring "sideways" until it's flush with the side of the hole in the PCB. At this point, the Scroll Wheel Spring should be in contact with one of the switches as well as the underside of the PCB.
- After, attach the Scroll Wheel to the Scroll Wheel Spring. There should be enough slack in the assembly so that you don't have to bend any of the plastic parts.

## STOP! Read the next step fully before proceeding.

## Step 13: Place the printed circuit board onto the Base

![enter image description here](https://lh3.googleusercontent.com/pw/AM-JKLXn6CMqZPissTqo2fGrEPH3sbDFfvb3TDOdIwDAMeGIMkQzKd2nZtZyWdatKKVQ-Pr9itgIiy5cYhwJ0yBkdZCYg0C2tyLykR27aqTkrLhDMHKnk5nhfGyvVr9m6eH1qfa_dPAPJBPG7M69WPDhrsm2=w1163-h775-no?authuser=0)
- **DON'T** push the Scroll Wheel into the Scroll Wheel Holder yet.
- **DON'T** screw the PCB down.
- Place the printed circuit board onto the Base. That's it.

## Step 14: Bend the flexible arm of the printed circuit board into place

![enter image description here](https://lh3.googleusercontent.com/pw/AM-JKLUDA5zFD4w-IALhlCnnvdbgpxuu7myKau-i4Mo39Zi1PmelMosRZA1o3djYv5BpzI9NFKg_XLm96A4Xy1xNnNRP6zij_IHT33hvC8Po5sLRzcQ1x_mzxVaMqKl10YnTf5ja_qW7Y1v9afcH0svSWxTx=w1163-h775-no?authuser=0)
- Gently but firmly bend the flexible arm and push the arm into the slot in the Base.
- In order to tell if the flexible arm has been pushed in far enough, check the alignment of the optic with the Base. The Base should be in contact with the optic.
- Hold the PCB down until the end of the next step, as it will probably pop out of the Base if you do not.

## Step 15: Screw down one corner of the printed circuit board

![enter image description here](https://lh3.googleusercontent.com/pw/AM-JKLXZoVBENk0eA6_sYuCWIvZJ4r2LTwmckHtsKkws6v-EK-VOrybifO-zQ8rWUbi3aWMRKcx6E4Pked_f2PkSE5Utp1Nv64qGV6cb9sRvpPvs8BYNTakH14ncsM1f6r1w5aF9-G7ef9TyydQj5Nm47Fsl=w1163-h775-no?authuser=0)
## Step 16: Slide the Scroll Wheel into the Scroll Wheel Holder

![enter image description here](https://lh3.googleusercontent.com/pw/AM-JKLX1K-ii3lVQiLvE4MHRQWGmyxZWcVQcUVOPAUKuWK0VlcW482wzjMlp2NvbRJzb3WKUewNpfxY1ZczTnT60EED5UEJ9Xofm5aJ8AYo-yDvNbSuvXUTe_ml9pu0XfhAfA1HKgA3sIj7XPAeDC2Zxd82E=w1163-h775-no?authuser=0)
- Don't **push** the Scroll Wheel down into the Scroll Wheel Holder. Instead, use the slack in the assembly to pull the Scroll Wheel Holder away from the Scroll Wheel Spring, and then gently slide the Scroll Wheel into the Scroll Wheel Holder.

## Step 17: Insert the other two screws into the printed circuit board

![enter image description here](https://lh3.googleusercontent.com/pw/AM-JKLVCtHyZmXb9mUcAIDWFcXdu8fdwpWr74yrtnxcM6ZP4LkI-TxZDMth0nDSG-TouFdtSRuXLQFAxABRZQ-Zu-FbVcsiWoaIpafmeMV92nbJjymRqjtVYh9Qaes1ssnv2_ZSUdshcCWjKPW3BBLoS2n2g=w1163-h775-no?authuser=0)
## Step 17-B (OPTIONAL): Adjust middle click force

Take this opportunity to check the click force of the middle click. It should be okay out of the box. However, if it isn't, it can be adjusted now.

**If the click requires too much force**:

Unscrew the PCB from the Base and [squish the Scroll Wheel Spring, as shown in this video](https://imgur.com/Ph6PeSI). You should have a spare in your kit, so don't worry about breaking the Scroll Wheel Spring. However, don't needlessly wail on it, either. **The goal is to oversquish the Scroll Wheel Spring**, since the click force can be adjusted "upwards" once the PCB is reattached to the Base.

Once the Scroll Wheel Spring is noticeably lower than before, reattach it to the PCB and reattach the PCB to the Base. The Scroll Wheel Spring is likely going to be pressing the button down; this is fine. [Gently pull the Scroll Wheel upwards, as shown in this video](https://imgur.com/vywAzNz).

You can always keep pulling the Scroll Wheel upwards, but if you pull it too much and need to squish it back down, you'll have to unattach the PCB from the Base, so go slowly!

**If the Scroll Wheel Spring is permanently squishing the switch, causing the middle click to be unresponsive**:

[Gently pull the Scroll Wheel upwards, as shown in this video](https://imgur.com/vywAzNz). You can always keep pulling the Scroll Wheel upwards, but if you pull it too much and need to squish it back down, you'll have to unattach the PCB from the Base, so go slowly!


## Step 18: Prepare the Top and the Buttons

![enter image description here](https://lh3.googleusercontent.com/pw/AM-JKLWzu2VN1KlKEfgwe2e12PWpcuaG79tHrPk5G2YbMDEFYZHwQhIwso0uzCGiYS_j-SJ32_96WyyGv_O-GAb7mKBOykQ96q6zMiud7ohwF5B-Lh1vyFWZdwAIYBfQHPGLKcE5nRO0iIbn3oxRPTgMotPl=w1163-h775-no?authuser=0)
Prepare the following components:

- Base assembly
- Top
- Small Buttons
- Big Buttons
- Screw x7
- Friction pad x4

## Step 19: Screw the Top to the Base

![enter image description here](https://lh3.googleusercontent.com/pw/AM-JKLVbx3wRxh0D2zB4Xt8Sxy6yI1ViAK0SEx8gIhLfMAmAbgUk-8LzObhVJbqdwQU9tCIZZxUvKdBE3dna0ElCDXINm_LepolGLB0i68HU4uuibFet3ixeLzjHfkAiXBeQA6Z3yWzlgQ9HdaYf-kRXf2BO=w1163-h775-no?authuser=0)

- *GO VERY, VERY SLOWLY!* If you drive the screws too quickly, there's a chance that the screws will rip apart the screw holes. This could make disassembling the Thumb impossible.
- Refer to the photo to see which holes must be screwed down now.

## Step 20: Screw down the Small Buttons

![enter image description here](https://lh3.googleusercontent.com/pw/AM-JKLXE4KejOUimSyNaOVq_TGyol9dgDwZzxn4xsitvDgsU83N2M_MQWWhCb874iwfJIkfYSD63d3uxrPDezn92Edf_Cm9jErJ_9D0I26AjSGnX50Ea6yzTvzGXxWow4JyC5ZkkjayGda6jbwezSSHHlQGo=w1163-h775-no?authuser=0)
- This step is tricky.
- The Small Buttons have to be aligned with the Top manually as the screw is being inserted.
- As you tighten the screw, check to ensure that the Small Buttons line up correctly with the Top. This will ensure that they do not interfere with the Big Buttons.
- If you're having difficulty inserting the screw into the Small Buttons, try driving the screw into the Little Buttons directly (instead of through the Base). That should help loosen up the hole.
- [See this video for an example of how to install these buttons](https://imgur.com/cIBJ8HN).

## Step 21: Adjust the Small Buttons click force

![enter image description here](https://lh3.googleusercontent.com/pw/AM-JKLWiudGKfC_YXaKmi7YLZ4LLXR-Yf8qr1UYUszi5IU-UIR5Hw3ILxW4kJGKyBq6bkcSROU5X4XJ8AaCBCRLIjgDNzCJeDrEsoiOBsCzPw4Z0Itu4gxml7YtikbhpxSkLRexaBCeXnCmCm4CuArj61B8f=w1163-h775-no?authuser=0)
- The Small Buttons that come with the kit may be positioned too "low", meaning that they are constantly depressing the switches.
- If this is the case, gently pull the Small Buttons upwards, bending the plastic as you do so.
- If you bend the Small Buttons too far or break them, there should be a spare set in the kit.

## Step 22: Screw down the Big Buttons

![enter image description here](https://lh3.googleusercontent.com/pw/AM-JKLUJ0sbOx_1OfxfEpdvvtygrg0VZwunmGP1-Req_L4IdOe3WI_RYlFlbqg8qA0MOrNCjxaJth3g-19rIiIz-gdKLf6lRmWwqae8ayvs24pKWccnTOdbCSOTDfNe1iccXWf6833WzTyTVXasSeOemv5pE=w1163-h775-no?authuser=0)
- It can be a bit tricky to get the Big Buttons into the Base, so try not to bend them out of place during insertion.
- [Here's a video showing how to insert the Big Buttons](https://imgur.com/UkSgBKs).
- It might help to insert one of the screws partway, then insert the second all the way, followed by finishing the first screw.

## Step 23: Place friction pads onto Base

![enter image description here](https://lh3.googleusercontent.com/pw/AM-JKLWdwGguzlLCHuHj1B6GFSzphUKdlHoKOZr4_ifsmvADm6ZvrWNhjK_TkA0PXkq5fUqr85lgROTk_XmKkrrxYe4dSmuCJS-zd4Sd3eblCg-I9xPi2nuBZfQKmYKTMOKOPmmhYtjINY1z-RZU5w9wspcz=w1163-h775-no?authuser=0)
- Find the four small, shallow holes on the Base. You will be placing the friction pads over these small holes in the next step.
- The placement is not too important, so do your best, and don't worry too much about it.

## Step 24: Prepare bearing press jig
![](https://lh3.googleusercontent.com/pw/ACtC-3fcHifwU-lceEx1MLBdimwCm6YiIihikVyH3o47rS98Kh0aqGivpEWOL1eh6f2ibLkXw1d3fMRY59Sdsr3q6CPVXu1lPp6L0VYicMQjhEkzmbeZhL7hxrkcK6QJq7s_bKvyd2hAVz7fV529o8yORZbG=s969-no?authuser=0)

Prepare the following components:

- Bearing Press Jig
- Roller Bearing Dowel x3
- Roller bearing x3

## Step 25: Insert roller bearing and Roller Bearing Dowel into Bearing Press Jig
![](https://lh3.googleusercontent.com/pw/ACtC-3fRT6fulgpn47hSmfqh7kCG2iNbNzv_x9CD6Zf1nxVRncDQu5ytk1cDuZFMIYnj_wwY0HwsVe3UukCv6-x9x2GiOXHWvwtCeBj57Src-WgTk7csrvDrtiUCFy6ahzs6LfD9mK1mJ34lM7AamE3TEte2=s969-no?authuser=0)

## Step 26: Press the Bearing Press Jig together
![](https://lh3.googleusercontent.com/pw/ACtC-3d8_AnAnkjIbIy7z6Q8JS7EZJ8dG0vs0KRHT8hP5Rz-Dxz9qb992tmbLi10SfHgHt7-vNjDeKbpwyhoTiD8J3Tb9qNSTWhlCfKPTFQv-HdQ2HCkcNNwnsLWk5u_mlPgqrjlei9TVceGlfCAmZrfqRcK=s969-no?authuser=0)

This may require a surprising amount of force. Try your best not to bend the Roller Bearing Dowel, but if you do, there should be spares with your kit parts.

## Step 27: Remove bearing from Bearing Press Jig and repeat
![](https://lh3.googleusercontent.com/tDT3xaB105S_s87Qs_729WFTWj3YVGqZBMyM6iDCvnXjb93gdMC2k8QVjuNm4xRo3OSPbs94wE8G5tSKz1lqxZZ5-lh6UbCnuZe-MK3Kw9_pmYj7oO-aeVz_lP5aVHtzvQfxXNqiQHqFckddRPZ7VWgzCURwY6DpRRASEitkvFmKcn7hbTt7kUHNXZXzxy1Q85U6vun5VZ54P84xDU0AASsqPj1Sfo1P1E83_K9xhSASliFd4qUPL03XtejmRMNGbASAVO8zUBVn6qWFMMgayJRpsnYq225TEktqEpgv4raeZYyNVhL2YepfmQtKoReyFExeRNz5oGlZ_1_iae8KhKnmK5ZHMyTMw_sNZxUyghzEZFbSMm4WZmmP96-XFdSv8IPMjv1CdUFhDpP6b1d8i_jpPMLMG0aFzMoRkyX_rh_DVdpG-CoM8lZlMsRwT2vy5H_Mrju9At7a2Vn-8OcLs9hELAUmqgOrlJqwhCLgJIHXSz_XuLG6RlBsJFUvVIGreR_8YOS84lU0DatIqockhYvJ9leT-xbO6w4AAdo6da0DMW818BTXIWRd3CkjlZjSsOjymYaTJSu6U-doglnrrqr51DS-OgIfZyq91sJucVUwqT3Ow5oQNEz3bMi55IMBPmDCaZGBjtPXv2GHKi1JS3S3DLBxBqjAz4_rcqw8JLPRsrGSZZjimy4oNaNOUklme6bmEeaBL7sQ3AkBsnBNFKKWD2uyHxDNFZuQxT66FmiCf3M=w1454-h969-no)

At the end, all of your bearings should look like this.

## Step 28: Insert roller bearings into Top
![](https://lh3.googleusercontent.com/XnP0djOr1WwefBp4rDly1YdNyW2AQhd-coKtscZKv4xwLYQmJh_O-Yihrh0kl4qVAVJzwqvUfclbO-AARVt4Oj-sKAitXEjXrTa9eQkSTTAPYWJnLc7gkS8j-tN1GtmaKbSNINXwkJ6ZZMrajByS7vWSRSjNuC8hHUd_JKAmnY9irJVoUA94iEWYrB4KBVxBaU0esIEXEof3rUggpv_uvVDYDBlDYpmaFRC0tnzvHJRxh-NW0WDAP2H9yjmCHNOmo04t-DF5EK2o4DYGlYeZ-amr1TsrGEmFdWtrc61bnUenfm0Ulv03gWHOZauP4YzcY2UQReYbF-dNYhlvbFwStHIYuEG4NqCsLKivuc42vBo89eCMaUe34BptrLVSyakLd0pp4gIjZql1-fCpfeGk4Gql2eRTs9QVwKzJsBwZdpzvZLcKFdvOpXAkSpD-GL50yMmYE74fzZa5wMb_8JUfeaLCtKLGSdMXIuDj7CgYarGZHs0hIhD-ACPOcFSUXrhXLrK4qHVwiHV3OXJ99RrEamD6_zqgOKKweBi3jInbRoLBHl9HRzRL9QureF2lYC0jbQuoM6jrkkHSKEcjGtVyIJyOfErP4hwQwMo2PbWC-OmimmXa6t3s9LkQxW-vgFXw4GfPPEDDSHsh99zX4VRnrvDOXaqatlAfMJVqVTLfOBUb8dkteuhFbpbdQH0xvRvradtn3gbNgk3ScUEUsCPk_RUCHkUBFVKLJzOjqXzPIXoa03s=w1454-h969-no)

- Ensure that the bearings are pressed all the way into the case. If the bearings aren't seated all the way, there's a good chance that the ball will become badly scratched.
- Needle nose pliers or some similar tool can be used to ensure that the bearing is fully seated.

## Step 29: Insert the ball

![enter image description here](https://lh3.googleusercontent.com/pw/AM-JKLXF35D3c_LNLnaDICbFHZUMUzRTwMVlpzDU2h1Zjlfki0XgKMslRSTw4i_e5I_ryWua0hl02WTJGM8oGjsCZ4ykeSifcZZfiO9Cj-GcIcRpDlu1iL_5mtLcsChhF4PMpVXrc5I01RoHnItUm0GQUf2v=w1163-h775-no?authuser=0)
## Step 30: Verify that the Ploopy Thumb Trackball is working correctly

Plug the trackball into your computer. The buttons should be clicking, and if you move the ball, it should move the cursor.

Note that the bottom-left button (just below the "Back" button) is the DPI switch. It cycles between 1200, 1600, and 2400 DPI.

## Step 31: Spin the ball to break in the bearings

The bearings are a bit scratchy when they're new. To prevent them from jumping around during initial use, spin the ball with some Latin dance vigour for about three minutes. That should be enough to break them in.

The bearings will take about a week to become fully broken-in.

## Step 32: All done!

Congrats, you finished building the Ploopy Thumb Trackball!

It's done! Love it, use it, but don't you dare abuse it!
