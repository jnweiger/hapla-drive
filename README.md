hapla-drive
===========

A harmonic planetary drive


Featured in
-----------

*  http://wiki.fablab-nuernberg.de/w/Ding:Zahnr%C3%A4der_mit_Inkscape

*  https://www.youtube.com/watch?v=z35IinY_kY0

References
----------
* https://mevirtuoso.com/wolfrom-3k-planetary-drive/
* https://www.matec-conferences.org/articles/matecconf/pdf/2020/13/matecconf_pt2020_01001.pdf
* https://en.wikipedia.org/wiki/Epicyclic_gearing#Compound_planetary_gears
  "special variation" ... "This had two outer ring gears, each half the thickness of the other gears. One of these two ring gears was held fixed and had one tooth fewer than did the other"
* https://www.powertransmission.com/unconventional-gear-profiles-in-planetary-gearboxes
  "wolfrom arrangement"

Transmission ratio
------------------
Tooth count names:
S = SunWheel (input)
Pa = First Planetary stage, meshes with fixed ring Ra.
Pb = Second Planetary stage, mounted onto Pa
Ra = Ring gear, mounted fixed.
Rb = Output ring gear. Mounted in a large bearing.

i = (S + Ra) * Pa * Rb / ( S * (Pa*Rb - Ra*Pb))

Example
-------
S = 7; Pa = 9;  Pb = 10; Ra = 25; Rb = 28

i = 576.0 with module2 = 0.8888 * module1


Same Pitch
----------
If all gears have same pitch, then this simplifies to:

Ra = S + 2*Pa

Ra - Pa = Rb - Pb

Rb = Ra - Pa + Pb


i = (S + Ra) * Pa * Rb / ( S * (Ra - Pa) * (Pa - Pb) )
