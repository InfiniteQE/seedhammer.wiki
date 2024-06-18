[Seedhammer](https://www.seedhammer.com) is an amazing community [contribution](https://github.com/seedhammer/seedhammer/), and I would strongly suggest you support them.  You can find [Seedhammer on X](https://x.com/SeedHammer).

Here are my draft notes on building a DIY Seedhammer, which is a Chinese Markingway CNC engraver, which comes with ThorX software included.

There are numerous sellers of this engraver on eBay and Aliexpress, in my country by far the cheapest is Vevor which sells thousands of products under its label.

With the 5% discount coupon "sausage5" this works out to AUD$543.39 = USD$367, with free shipping.
(Edit : currently AU $664.99 with the 5% off coupon "VVFANS")

Whilst there is no guarantee that ordering this engraver from eBay or Aliexpress will be compatible with Seedhammer, I can vouch for the Vevor machine's compatibility.

### Required components : 

[Vevor](https://www.vevor.com.au/marking-machine-c_10477/electric-metal-engraving-machine-sign-marking-nameplate-dog-tag-200x150-mm-p_010999725411) / Markingway engraving machine 200mm x 150mm

[Polycarbonate sheet](https://www.bunnings.com.au/suntuf-400-x-400-x-12-5mm-clear-palsun-polycarbonate-sheet_p1010485) 400 x 400 x 12.5mm

M3 20mm cap head screws x 7

M3 washers x 6

M3 nut

[M3 1.5mm head 14mm screws](https://www.aliexpress.com/item/1005002224616407.html) x 6

[M5-M3 threaded inserts 12mm length](https://www.aliexpress.com/item/1005004714510869.html) x 6

M2 hex key

[M5 spiral tap](https://www.aliexpress.com/item/32907060618.html) suitable for polycarb

### Recommended additions : 

M3 nyloc nuts

Spare M3 nuts

2.5, 3mm, 4mm drill bits

[Dremel + drillpress stand](https://www.dremel.com/us/en/p/220-01-26150220aa) or similar (I used a Proxxon)

Table saw (for cutting the polycarbonate)

Hand held power drill if your dremel/proxxon collet is too small for the 4mm drill bit

Sharpie marker

Automatic centre punch

[Bondhus T handle](https://bondhus.com/hex-end) hex key (M3 screw should have 2mm hex head)

AC Adapter with USB port + USB-to-MicroUSB cable - this is needed to power the PiZero for long (hours) engraving sessions - do not use a USB battery which I've found will shut off after some time when powering a low power draw PiZero.

### Other requirements :

Seedsigner

MicroUSB OTG adapter (must be narrow)
- [Official Pi adapter](https://thepihut.com/products/micro-usb-otg-adapter-for-raspberry-pi-zero)
- [Orico adapter](https://www.aliexpress.com/item/33039884466.html)

MicroSD card x 2

MicroSD (+/- SD adapter) Reader for your computer

[Balena etcher](https://etcher.balena.io/) (for Seedhammer and Seedsigner ISOs)

Windows 10/11 PC or windows VM

ThorX softwware

### Getting started

Provided you can find a PiZero 1.3 with headers preferable over PiZeroW which has WiFi/BT, you'll need a 3D printed enclosure and joystick, waveshare screen and PiZero camera.

Seedhammer SH0x plates fixation : 
I don't have welding skills, so I chose to use threaded inserts instead. The steel deck that comes with the engraver is about 3mm thick laminated iron/steel (magnetic).

I replaced it with a 12.5mm polycarbonate sheet, unscrewed the steel deck and used it as a template for sizing the polycarb and locating the holes.  You'll be best served with a table saw to make straight cuts.

I was conservative with the 6 x m3 deck screws as I didn't want the deck to move, this proved to be impossible to align all holes perfectly without upsizing them, probably not an issue if you use 20mm M3 screws with washers.

Next step is to mark the SH plate holes. The Vevor machine ships with ThorX software on USB, mine was corrupted by the magnets in the box, but Vevor support gave me a download link for ThorX.

Edit : It maybe possible to skip ThorX and use [Seedhammer's Marking tool](https://github.com/seedhammer/seedhammer/blob/main/cmd/markers/main.go) instead

ThorX is closed source windows only software, I would not recommend you use it for for mnemonic seed but is probably fine for non secret information like your XPUB or Wallet descriptors.  I'll leave it up to you whether you ever want to connect your engraver to ThorX after you've used it with Seedhammer to engrave a mnemonic seed.

I installed Windows 10 ARM in Parallels 17 for M1 iMac in an isolated VM, then installed ThorX and the USB FT driver.  You'll need to Right click > run as administrator all of the installers. ThorX gives a database error if you don't run it as an administrator.

Tutorials :
Windows compatibility
Run as administrator
FT driver

Seedhammer give the SH03 mounting coordinates, once you've installed your polycarb deck, make 6 circles of 0.5mm x 0.5mm centred on coordinates :
100,3
179,3
100,52
179,52
100,131
179,131

And run, this should give you 6 circles matching up with SH01/02/03 plate mounting holes

I then unmounted the polycarb deck from the Vevor, and used my mini drillpress these from 2.5mm, 3mm and 4mm (the proxxon collet could not fit the 4mm drill bit, so I did this with a handheld power drill).  Between each upsize I tested with the SH03 plate on top to confirm the holes were perfectly centred.

I then used an M5 tap and grip to hand tap the 6 mounting holes. (Beware if using a tap designed for metal instead of a spiral tap, the heat can melt the chips such that you risk stripping out your new threads when backing out the tap)

Next I loaded a M3 nut on a 20mm cap head screw, followed by the M5-M3 12mm threaded insert.  For each mounting hole carefully use a Bondhus T handle hex key to screw in the threaded insert until it is flush.  You should have minimal resistance threading the insert, otherwise your tapped hole is no good, abort.

You want no threaded insert metal at all above the polycarb deck, but equally you don't want to thread too far beyond or the polycarb surface will warp.

Once all six mounting holes are complete, check with a SH03 plate and if it's perfect, you can reattach the polycarb deck to your Vevor with 6 x 20mm M3 cap head screws (m3 washers underneath recommended) into the Vevor's aluminium frame.

Edit : Before reattaching the polycarb deck, I suggest that you tighten all 4 screws for the Red USB control board.  I found that after engraving a couple of plates these screws came completely undone and most were loose parts inside the engraver.  You'll need a long narrow screwdriver to reach the rear 2 screws of the PCB which you access through the holes in the blue metal enclosure at the rear.  This Red PCB is  sitting on posts, I found one of the post securing screws (M3) coming through the bottom of the engraver had worked itself undone and was lost, I would suggest you also check that these are tight after each engraving session.

### Next steps

Congratulations you are now the proud owner of a DIY Seedhammer, one you've assembled yourself from general purpose parts, and allows you to easily inspect for tampering through the clear polycarb deck.

I suggest you head over to [Seedhammer](https://seedhammer.com/shop/cart) and order some SH02 and SH03 packs to get started on your Self Custody Multisig journey and join the [Seedhammer Telegram community](https://t.me/seedhammercommunity).
