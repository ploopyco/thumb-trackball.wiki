
# BEFORE YOU DO ANYTHING, READ THIS FIRST.

**Do not flash new firmware until you've verified that the electronics are all working.**

Finish building the trackball, plug it in, and use the stock firmware for about five minutes. Verify the buttons are all clicking. Verify that the cursor is moving. Verify that the scroll wheel works. Unplug the trackball, hold the "forward" button (the button closest to the USB port), plug it in, let go of the "forward" button, and verify that the trackball is in "bootloader" mode (the cursor won't be moving).

Once you've verified that it all works, you can flash new firmware.

## Main Instructions

**TODO top-down of all parts in the kit**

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

**TODO PCB with PMW unsoldered**

Prepare the following components:

- Printed circuit board
- PMW-3360 chip
- PMW-3360 optic

The PMW-3360 chip will come in a small piece of foam. Go ahead and remove it now.


## STOP! Read the next step fully before continuing.

## Step 4: Solder PMW-3360 sensor to printed circuit board

**TODO photo of closeup of PMW, showing orientation of chip**

Before soldering:
- **MAKE SURE THAT THE PMW-3360 IS ORIENTED CORRECTLY BEFORE YOU SOLDER IT!** This is a really easy step to mess up, so *CHECK IT TWICE!*
- See the photo for clarification. Note the orientation of the text on the chip, as well as the pattern of dots on the chip. Also note the "1" on the printed circuit board.
- Once you are absolutely sure that you have oriented the PMW-3360 correctly, solder it down.
- The sensor must be flat down as far as it can possibly slide into the holes before soldering. Don't let it "float" while you're soldering the first pin down.

## Step 5: Remove the tab of kapton tape on the PMW-3360

**TODO photo of exposed sensor, no kapton tape**

- Try to do this in a dust-free environment.
- Check your solder joints during this step to ensure that they are good.

## Step 6: Attach the optic to the PMW-3360

**TODO photo of the optic attached**

- Orient the optic correctly before insertion. It should **NOT** require any force to insert fully; if it does, remove it and check the orientation before trying again.
- Set your soldering iron's temperature to around 500F or 260C. Find the small posts that are poking through the PMW-3360 chip. Using the flat side of your soldering iron, squish them flat. You're trying to make them bow out (kind of like a mushroom) so that the optic stays in place.

## Step 7: Remove the small tab in the PCB

**TODO photo of tab removed from PCB**

- You can use a pair of pliers to remove the tab.
- Alternatively, gently bend the PCB with your fingers close to the tab; the tab should snap off.
- Be careful! These sorts of tabs will cause little bits of fiberglass to go everywhere. These bits of fiberglass are very hard to see, but they are not good for you. Try removing the tab while holding the PCB over a garbage can.
- Once the tab is removed, the PCB will be quite flexible. Do not flex the PCB unnecessarily; store it somewhere carefully so that it is mostly flat.

## Step 8: Prepare the Base

**TODO photo of all the following components**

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

**TODO photo of assembled scroll wheel**

- Place the O-rings onto the Scroll Wheel. The O-rings are very strong and should not break during this step, even if you're quite rough with them.

## Step 10: Move Scroll Wheel to correct position on metal dowel pin

**TODO photo scroll wheel assembled with scroll wheel holder and scroll wheel spring**

- You'll need to use the Scroll Wheel Holder and the Scroll Wheel Spring for this step.
- Slide the Scroll Wheel into the Scroll Wheel Holder and the Scroll Wheel Spring.
- Seat the Scroll Wheel in the center of the Scroll Wheel Holder and the Scroll Wheel Spring.
- After you're finished, put the Scroll Wheel and Scroll Wheel Spring to the side for now.

## Step 11: Insert the Scroll Wheel Wolder into the Base

**TODO photo of this**

## Step 12: Clamp the Scroll Wheel to the printed circuit board

**TODO photo of scroll wheel clamped to PCB**

- Manoeuvre the Scroll Wheel Spring through the hole in the middle of the PCB.
- Slide the scroll wheel spring "sideways" until it's flush with the side of the hole in the PCB. At this point, the Scroll Wheel Spring should be in contact with one of the switches as well as the underside of the PCB.
- After, attach the Scroll Wheel to the Scroll Wheel Spring. There should be enough slack in the assembly so that you don't have to bend any of the plastic parts.

## STOP! Read the next step fully before proceeding.

## Step 13: Place the printed circuit board onto the Base

**TODO photo of printed circuit board placed onto Base**

- **DON'T** push the Scroll Wheel into the Scroll Wheel Holder yet.
- **DON'T** screw the PCB down.
- Place the printed circuit board onto the Base. That's it.

## Step 14: Bend the flexible arm of the printed circuit board into place

**TODO photo of PCB bent into Base**

- Gently but firmly bend the flexible arm and push the arm into the slot in the Base.
- In order to tell if the flexible arm has been pushed in far enough, check the alignment of the optic with the Base. The Base should be in contact with the optic.
- Hold the PCB down until the end of the next step, as it will probably pop out of the Base if you do not.

## Step 15: Screw down one corner of the printed circuit board

**TODO photo of one screw being screwed into Base**

## Step 16: Slide the Scroll Wheel into the Scroll Wheel Holder

**TODO photo of scroll wheel holder being pulled**

- Don't **push** the Scroll Wheel down into the Scroll Wheel Holder. Instead, use the slack in the assembly to pull the Scroll Wheel Holder away from the Scroll Wheel Spring, and then gently slide the Scroll Wheel into the Scroll Wheel Holder.

## Step 17: Insert the other two screws into the printed circuit board

**TODO photo of all screws being inserted into PCB**

## Step 18: Prepare the Top and the Buttons

**TODO photo of Base, Top, and Small Buttons**

Prepare the following components:

- Base assembly
- Top
- Small Buttons
- Big Buttons
- Screw x7
- Friction pad x4

## Step 19: Screw the Top to the Base

**TODO photo of Top being screwed to Base**

- Refer to the photo to see which holes must be screwed down now.

## Step 20: Screw down the Small Buttons

**TODO photo of small buttons being screwed to base**

- This step is tricky.
- The Small Buttons have to be aligned with the Top manually as the screw is being inserted.
- As you tighten the screw, check to ensure that the Small Buttons line up correctly with the Top. This will ensure that they do not interfere with the Big Buttons.

## Step 21: Adjust the Small Buttons click force

**TODO buttons being pulled upwards**

- The Small Buttons that come with the kit may be positioned too "low", meaning that they are constantly depressing the switches.
- If this is the case, gently pull the Small Buttons upwards, bending the plastic as you do so.
- If you bend the Small Buttons too far or break them, there should be a spare set in the kit.

## Step 22: Screw down the Big Buttons

**TODO photo of big buttons being screwed to base**

- It can be a bit tricky to get the Big Buttons into the Base, so try not to bend them out of place during insertion.
- It might help to insert one of the screws partway, then insert the second all the way, followed by finishing the first screw.

## Step 23: Place friction pads onto Base

**TODO photo of friction pads on base**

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

**TODO photo of thumb with ball**

## Step 30: Verify that the Ploopy Thumb Trackball is working correctly

Plug the trackball into your computer. The buttons should be clicking, and if you move the ball, it should move the cursor.

## Step 31: Spin the ball to break in the bearings

The bearings are a bit scratchy when they're new. To prevent them from jumping around during initial use, spin the ball with some Latin dance vigour for about three minutes. That should be enough to break them in.

The bearings will take about a week to become fully broken-in.

## Step 32: All done!

Congrats, you finished building the Ploopy Thumb Trackball!

It's done! Love it, use it, but don't you dare abuse it!
