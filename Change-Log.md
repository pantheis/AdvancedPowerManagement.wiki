---------------
10/11/2012
1.0.9-IC2_1.106: An active redstone signal will now disable the charging bench from accepting energy from the energy network. You can still charge items inside the bench and use the power slot to provide power to the bench, but it will not draw any energy from the network. Thanks for the idea, shadoskill!

Fixed a bug causing the charging bench to not notify blocks nearby properly when it's removing itself. This caused things like attached levers to not pop off.

Revamped versioning to be based on Jenkins ANT building of mod. New versioning is Major.Minor.Build-IC2_Version and it is now packaged inside a JAR file leading to a smaller release size.
<br>
---------------
10/02/2012
1.3.2.B3: Removed wrench support for now, use a pickaxe, or even your fists work.
Added direct support for player armor slots in the GUI and added texture changes to show the charge level on the sides of the block.
Limited energy storage upgrades to 64. You can add more but they will be ignored. It made no sense for the HV Charging Bench to allow over 200 million of EU to be stored.

Known bugs: If you spawn armor in creative mode, then using the survival inventory tab from creative mode, shift-click it into the creative armor slots, then open the GUI of a Charging Bench, the armor disappears. This does not happen if you manually drag and drop the armor from the survival inventory tab onto the proper armor slot. From everything that I can tell this is a bug in vanilla Minecraft. It does not happen in survival mode so it isn't as serious as it could be, but you've been warned. I will continue to work on finding a fix for this as it's still annoying.
<br>
---------------
09/30/2012
1.3.2.B2: Fixed mcmod.info, no longer crashes on startup. Oops! Also temporarily disabled wrench support to work around a tile entity invalidation issue. Just use a pickaxe to remove the bench. You always could anyways. :)
<br>
---------------
09/29/2012
1.3.2.B1: Initial Release
