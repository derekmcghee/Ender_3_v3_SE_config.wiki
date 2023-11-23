So ya this was a thing for me. Theres "Outdated", theres "from the begining, but we dont do that anymore," and my personal favorite... "You did what because of why??"  

All jokes aside, there was alot of different ways and guides out there that just kept confusing the fuck out of me until I finally 2 pieced it all together, so if youre still here, ill get to it and lay it out for you!

My definition of Klipper is - a workflow that uses a GRBL style system of GCODE, Similar to Marlin, but unlike marlin, The back end and the printers firmware are completely separate as far as the end user is mostly concerned. The confusing thing to new klippy_shakers like me, was that the Klipper RPI side is used, interacted with, caressed and loved, and treats you the same once you get the grooove, the opposite of Marlin.

This Smashing is going to be a Klipper install with all the fun bells and whistles for the new Ender 3 v3 SE by Creality!

For Full Disclosure, I am not an affiliate of any kind, and i wish i made money off links i posted on the internet. Click safely knowing i get nothing from it besides the laughs and the sharing.

![Ender-3V3_SE](https://github.com/derekmcghee/Ender_3_v3_SE_config/assets/8764038/596a0f11-08a4-4c17-ba5c-368f763e1780)

Getting Start on the Install!

   - Software Used in this guide.

      1.Raspberry Pi Imager - https://www.raspberrypi.com/software/
      2. PuTTy SSH Client - https://putty.org/
      Look! A WORTHY FOE! CHOOSE YOUR PATH, Adventurer!
      3a. Notepad++ and from its plugin admin - NppFTP - SSh/FTP for Notepad++ (This is what I used)
      3b. Filezilla or some sort of FTP, or your choice of how you know best to move files between your PC and your RPi/MCU

Now, Lets begin your path to the darksieeeeeeeeeeeeeeeeeeed!

Format your SD card per RPi instructions and reqs. I recommend to use the official SD Association SDFormatter.
![Screenshot 2023-11-20 090412](https://github.com/derekmcghee/Ender_3_v3_SE_config/assets/8764038/f276d3aa-3d99-4b3c-b748-fcfea2d38911)

Launch the Rpi imager and choose Raspberry Lite OS Install.
![Screenshot 2023-11-20 090517](https://github.com/derekmcghee/Ender_3_v3_SE_config/assets/8764038/7fe5d073-41b4-479f-9a07-60c0f1c546f2)

Before begining buring the image. Make sure you click the settings gear to Name your Pi, set up your SSH login info, and set up a wifi connection if not using ethernet LAN.
![Screenshot 2023-11-20 090535](https://github.com/derekmcghee/Ender_3_v3_SE_config/assets/8764038/d53ab063-600a-46aa-8798-474cf1302007)
![Screenshot 2023-11-20 090548](https://github.com/derekmcghee/Ender_3_v3_SE_config/assets/8764038/cb636d98-8fd5-44f0-b561-843fb3e06884)

Now its time to - BURN BABY BURN BURN! And on to the next step!

