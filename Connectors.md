These are the connectors on the PSU. You could create extension cables in order
to run the machine with the PSU outside of it for testing.

__Molex mini-fit jr 6-way__ is the large 6-pin connector to the daughterboard [Digikey link](https://www.digikey.com/en/products/detail/molex/0766500076/2115933)
  
__TE Connectivity Economy 2.5 4 way__ is the smaller one next to it [Digikey link](https://www.digikey.com/en/products/detail/te-connectivity-amp-connectors/1744417-4/4730270) [mating connector](https://www.digikey.com/en/products/detail/te-connectivity-amp-connectors/1969588-4/5021426)

__Molex 30-way 1mm ribbon cable__ note top on one side bottom on the other [Digikey link](https://www.digikey.com/en/products/detail/molex/0152670468/4427333)

This is the pinout of the ribbon cable:

![Ribbon cable pinout](https://raw.githubusercontent.com/buxtronix/glowforge-psu/main/images/ribbon-pinout.png)

There are two cable bundles between the two PCBs inside the supply. Each cable is terminated by JST PH2.0 connectors. One
cable is 7-way and other is a 9-way. It might be possible to make extension cables to ease testing.

The high voltage wire is UL3239 40kv 22AWG, about 7 feet. This is the infamous "red wire" that's know for its
insulation failing. Its internal connection is encased in a silicone potting compound and removal/replacement requires
specialised skill and equipment.


