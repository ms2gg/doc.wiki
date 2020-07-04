# Preparation

Clear a work space and ensure you have all items on the [bill of materials](https://github.com/ms2gg/doc/wiki/Bill-of-Materials) at hand.

# Dry Fit the Case Parts.

This will not only uncover any areas that may need tweaking but will also let you familiarise yourself with the parts and how they fit together. The various parts are referred to as marked on the diagram below. Note the orientation of the *edge connector mount* (large feet down) and the bevels on the *cable cover*, *base* and *spacer* parts.

![Exploded diagram](https://github.com/ms2gg/doc/raw/master/images/exploded.png)

# Prepare the Edge Connector

The 40-way ribbon cable is used to connect the PCB to the edge connector. The following assumes you are using an IDC-style connector. If not, it may still be useful but you will obviously need to strip and solder the individual wires.

As there is limited space for this ribbon cable, the wires must be spread out evenly before connecting to the edge connect itself. First, mark off two lines on the cable: one about 12mm (1/2") from the end, the other another about 25mm (1") from that.

![Cable marking](https://github.com/ms2gg/doc/raw/master/images/01_cable_marking.jpg)

Now split off the last three individual wires (opposite the red stripe) right down to the second mark, then do the same for the following 5 but keep them together as a group.

![Cable grouping](https://github.com/ms2gg/doc/raw/master/images/02_cable_grouping.jpg)

To make the cable flexible side-to-side, use a scalpel/Xacto knife to split the individual wires in each of the grouped bundles **but only between the marked lines**. Keeping the groups intact like this makes it easier to locate them on the edge connector. Cutting a short length at a time using a downward pushing motion will help avoid nicking the insulation.

![Cable separation](https://github.com/ms2gg/doc/raw/master/images/03_cable_separation.jpg)

Ribbon cables are usually just crimped into IDC connectors but because we're not using all the positions it can be easier to push them on manually. Used a small, blunt edged implement like a flat screwdriver to push the wires into the teeth as shown. You may still need to crimp the connector up in a vice to get the rear shell on.

![Edge connector pinout](https://github.com/ms2gg/doc/raw/master/images/edge_pinout.png)

Note that the Master System connector does not follow the same numbering system as most edge connectors! When looking into the slot of the connector, Master System pin 1 is on the *top* right whilst on most edge connectors pin 1 is *bottom* right. On the rear of the IDC connector (where the wires are connected) the order is reversed left-to-right. This is why the pin numbers marked on the PCB are in what may look like a strange order - to allow simple connection to the IDC connector.

![Edge connector wiring](https://github.com/ms2gg/doc/raw/master/images/04_edge_wiring.jpg)

The edge connector can now be fitted to its mount using the M3 screws, nuts and washers as necessary. Fold over the ribbon cable so it aligns with the centre line of the edge connector. Although pictured here with the back fitted to the IDC connector, I would suggest leaving this off for now in case the ribbon cable needs to be adjusted or even replaced later.

![Edge mount](https://github.com/ms2gg/doc/raw/master/images/05_edge_mount.jpg)

# Prepare the Ribbon Cable

Fit the spacer into the base. One edge is beveled on both pieces, so they should clip together when fitted correctly. **Do not glue these pieces together** as they will need to be separated later. Check around all edges for a flush fit and no gaps.

![Spacer](https://github.com/ms2gg/doc/raw/master/images/06_spacer.jpg)
![Spacer fitted](https://github.com/ms2gg/doc/raw/master/images/07_spacer_fitted.jpg)

The ribbon cable is likely to push up slightly on the cable cover, which is pretty thin. It can help to slightly bend the cable cover downwards (the bevel on the sort edge facing up) at the rear. Applying some gentle heat will help but be careful not to melt the part.

![Cable cover](https://github.com/ms2gg/doc/raw/master/images/08_cable_cover.jpg)

The bevel on the short edge of the cable cover should fit into the groove on the base. The tabs at the other end are held down by the edge connector mount.

![Cable cover fitting](https://github.com/ms2gg/doc/raw/master/images/09_cable_cover_fitting.jpg)

To push the edge connector all the way down, you may need to help the cable cover down with something flat like a screwdriver.

![Cable cover fitted](https://github.com/ms2gg/doc/raw/master/images/10_cable_cover_fitted.jpg)

The front can now be fitted to the base. The open end should clip into place. If the clips are too tight, try slightly filing down the tabs on the front part. If too loose, fitting the screws will likely be sufficient to hold everything in place. These screws can now be fitted in the indicated holes. If still too loose, you may like to add a dab of glue but **don't do this yet** as you will need to disassemble these parts later.

Now is also a good time to check the fit of a Master System cartridge in the slot. It should slide in with little or no resistance but locate firmly into the edge connector. If too tight, try filing some material from the four "rails" inside the base and front parts.

![Rear screws](https://github.com/ms2gg/doc/raw/master/images/11_rear_screws.jpg)

Check everything is in place and fold the ribbon cable down flat. The cartridge back has a slightly raised line indicating where the ribbon cable will eventually be attached to the PCB. Line the cartridge back up with the open end of the base and, using this line as a guide, mark the ribbon cable.

![Cable alignment](https://github.com/ms2gg/doc/raw/master/images/12_cable_alignment.jpg)

For the following steps it will be easier to disassemble the case for better access. Using the mark from the previous step, extend a line across the cable, ensure this is square to the edge. We're going to cut the cable at this point, so be slightly generous - you can always trim back slightly if it turns out to be too long. Don't be too generous though, as there's no space for big folds of cable.

![Cable marking](https://github.com/ms2gg/doc/raw/master/images/13_cable_marking.jpg)

Trim the cable to this line, then mark another line about 6mm (1/4") from the trimmed edge. Now we need to strip all the wires at this end of the ribbon cable up to this line. This can be a bit fiddly, but one of the following options may work for you. It's a good idea to practise on the scrap piece you just cut off first! Mistakes here may mean having to make a new cable and re-fit the edge connector.

## Option 1: Splitting

The safest option is simply to separate the individual wires, allowing space for each to be stripped separately. This is however not the neatest option and handling the separate, relatively long wires can make it tricky to solder them to the PCB later.

## Option 2: Scoring

This gives the neatest result but also carries the highest risk of failure. Using an Xacto knife, **very lightly** score along the line a few times and fold back the cable. The conductors should just be visible between the insulation. Do this on both sides.

![Cable scoring](https://github.com/ms2gg/doc/raw/master/images/14_cable_scoring.jpg)

Now gently tease off the insulation. It's OK to lose the odd strand of wire but if more come away you will need to start over or try another technique.

![Cable stripping](https://github.com/ms2gg/doc/raw/master/images/15_cable_stripping.jpg)

## Option 3: Melting

This option is not as neat as scoring but does keep the individual wires together. I would not usually recommend stripping wires like this but it is a gentler on the conductors than the scoring method. Run the tip of your soldering iron down the lines on both sides. Be sure to clean the tip well when done.

![Cable melting](https://github.com/ms2gg/doc/raw/master/images/16_cable_melting.jpg)

Now pull off the insulation. It helps to split the insulation into chunks of just a few wires at a time.

![Cable stripping](https://github.com/ms2gg/doc/raw/master/images/17_cable_stripping.jpg)


# Soldering the Ribbon Cable

However you got to this stage, you'll want to tin those wires to keep the strands together. By bending the ribbon cable along its length, you can isolate each conductor, making room to twist the strands together.

![Cable tinning](https://github.com/ms2gg/doc/raw/master/images/18_cable_tinning.jpg)

When done, straighten out the conductors. The ribbon cable may have stretched out of shape a little, so trim and adjust as necessary. Ensure there are no shorts between adjacent wires.

![Cable tinned](https://github.com/ms2gg/doc/raw/master/images/19_cable_tinned.jpg)