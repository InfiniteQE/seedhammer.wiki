Seedhammer is an amazing community contribution, and I would strongly suggest you support them.

Here are my notes on building a DIY Seedhammer, which is a Chinese Markingway CNC engraver, which comes with ThorX.

There are numerous sellers of this engraver on eBay and Aliexpress, in my country by far the cheapest is Vevor which sells thousands of products under its label.

https://www.vevor.com.au/marking-machine-c_10477/electric-metal-engraving-machine-sign-marking-nameplate-dog-tag-200x150-mm-p_010999725411

With the 5% discount coupon "sausage5" this works out to AUD$543.39 = USD$367, with free shipping.

Whilst there is no guarantee that ordering this engraver from eBay or Aliexpress will be compatible with Seedhammer, I can vouch for the Vevor machine's compatibility.

Other requirements :
Seedsigner + MicroUSB OTG cable + MicroSD card

Provided you can find a PiZero 1.3 with headers preferable over PiZeroW which has WiFi/BT, you'll need a 3D printed enclosure and joystick, wave share screen and PiZero camera.

Seedhammer SH0x plates fixation : 
I don't have welding skills, so I chose to use treaded inserts instead. The steel deck that comes with the engraver is about 3mm thick laminated iron/steel (magnetic).

I replaced it with a 12.5mm polycarbonate sheet, unscrewed the steel deck and used it as a template for sizing the polycarb and locating the holes.  You'll be best served with a table saw to make straight cuts.

I was conservative with the 6 x m3 deck screws as I didn't want the deck to move, this proved to be impossible to align all holes perfectly without upsizing them, probably not an issue if you use 20mm M3 screws with washers.

Next step is to mark the SH plate holes. The Vevor machine ships with ThorX software on USB, mine was corrupted by the magnets in the box, but Vevor support gave me a download link for ThorX.

ThorX is closed source windows only software, I would not recommend you use it for for mnemonic seed but is probably fine for non secret information like your XPUB or Wallet descriptors.  I'll leave it up to you whether you ever want to connect your engraver to ThorX after you've used it with Seedhammer to engrave a mnemonic seed.

I installed Windows 10 ARM in Parallels 17 for M1 iMac in an isolated VM, then installed ThorX and the USB FT driver.  You'll need to Right click > run as administrator all of the installers. ThorX gives a database error if you don't run it as an administrator.

Tutorials :
Windows compatibility
Run as administrator
FT driver

Seedhammer give the mount coordinates, once you've installed your polycarb deck, make 6 x ThorX circles 0.5x0.5 at coordinates :

And run, this should give you 6 circles matching up with SH01/02/03 plates.





