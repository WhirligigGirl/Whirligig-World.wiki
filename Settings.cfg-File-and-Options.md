Found in GameData/WhirligigWorld/Settings.cfg, the settings file for WhirligigWorld contains a few customizable gameplay options. Changing the settings is simple, but in case you mess it up, I'd recommend that you back up the default settings.cfg file and change the filetype to settings.txt.

# Homeworld Swap

![A picture of Kerbal Space Center on Kerbmun, with a Kerbal X rocket on the launchpad and Mesbin, Graymun, and Derbin visible in the daytime sky.](https://i.imgur.com/9EWkFhz.png)

        //pick either Mesbin or Kerbmun.
	//default is Mesbin.
	//I highly recommend playing with Mesbin, it's a really fun challenge to play in this wacky homeworld.
	//However, if you REALLY want a more down-to-earth gameplay, let's rewrite history so that the colonists DID land on Kerbmun with a certain degree of success.
	//When set to Kerbmun, some of the science definitions may still refer to Mesbin as a homeworld, and you will revert to the stock tech tree.
	
	//---IF YOU'RE USING INTERSTELLAR CONSORTIUM AND WANT TO SWITCH TO KERBMUN---
	//You will also have to go in the IC settings add homePlanet = Kerbmun.
	//By default the homePlanet = Kerbin setting is commented out. If it isn't, change the existing homePlanet = setting to target Kerbmun.
	//And make sure you're using WW/Kaywell as the home star, both for Kerbmun and for Mesbin based space programs.

The homeworld swap feature, pioneered by my older mod Alien Space Programs, allows the user to change the location of the Kerbal Space Center to either Mesbin or Kerbmun.

**I highly recommend playing on Mesbin for a while before playing on Kerbmun**--one of the major points of Whirligig World is the uniquely challenging homeworld. However, if you have decided you'd rather experience the planet pack as a more conventional solar system replacement with a Kerbin-like homeworld, simply changing the value "Homeworld = Mesbin" to "Homeworld = Kerbmun" will allow you to start on Kerbmun.

Mesbin's surface may be a drab place, but remember that underneath all that rock, in lava tubes and caves, is a home with a rich, centuries old cultural history. Kerbmun may be better for Kerbals as a species, but Mesbin is still the home to your astronauts, and they will probably want to return to their families and friends just as much as if they had launched from Kerbin.

Kerbmun Space Program isn't quite as polished as Whirligig World proper, but it doesn't experience the SOI Kraken bug that plagues Mesbin Space Programs. Descriptions, Science Definitions, and Science Multipliers have been changed to account for the new homeworld. The backstory here is an alternate history. What if the U.S.C. Manifest Destiny hadn't crashed into Mesbin, but had instead successfully crashed into Kerbmun?

Now that Whirligig World has support for Kopernicus' Unique Body Identifiers, it is possible to change this setting without breaking your save files. But to be safe, it's probably best to backup any save files you care about before attempting this.

**Unofficial Mesbin to Kerbmun Infrastructure Challenge**

So you want to get a taste of life on Mesbin without staying down on that horrible spinning pancake forever? Want a breath of fresh (hypoxic) air? Well here's the unofficial colonization challenge. Fulfill these requirements and you have my permission to continue your save file on Kerbmun, no judgement. ;)

* Mesbin Orbital Infrastructure: You must have set up the mining/refining/refueling infrastructure to launch passengers into Mesbin orbit and return them safely to Mesbin.
* Mesbin Trans-Orbital Infrastructure: You must have set up the mining/refining/refueling infrastructure to move passengers between Low Mesbin Orbit and Troymin and/or Kerbmun.
* Kerbmun Infrastructure: You must have set up the mining/refining/refueling infrastructure to land passengers at a Kerbmun surface base which can support kerbals, and then refuel the vehicle, and return to orbit and repeat.
* Mesbin/Kerbmun Freight Lines: You must have set up the infrastructure and have the spacecrafts capable of sending cargo, be it new base parts or new vehicles, from Mesbin to Kerbmun.

Once all of this is completed, you can go into the settings.cfg file and move the homeworld from Mesbin to Kerbmun. This should be a seamless transition.

# Realistic Asteroids

        //Pick either True or False.
	//default is True.
	//When set to False, the densities of the new asteroid types will be divided by 100 to bring them more in line with stock asteroids,
	//and the sizes of asteroids will be reset to the stock scales
	//Does not apply to Diddmun.

This setting enables or disables realistic asteroid densities as discussed in the Asteroids wiki page.

# KronometerMode

	//Pick MesbinClassic, MesbinKerbin, MesbinEarth, or Kerbmun.
	//Default is MesbinKerbin.
	//Requires the Kronometer plugin to be installed to do anything.
	//This setting will determine which clock system is used.
	//MesbinClassic: 1 day is equivalent to 1 hour, with 40 40-second long moments making up each day. 1.063125 seconds per second.
	//MesbinKerbin: 1 Fortnight is split up into 6 hours, with 60 minutes per hour and 60 seconds per minute. 1.1025 seconds per second.
	//MesbinEarth: 50 days are split up into 24 hours, with 60 minutes per hour, 60 seconds per minute. 0.984375 seconds per second.
	//Kerbmun: 1 day is equal to the Kerbmun day, split into 30 hours, with 60 minutes per hour, 60 seconds per minute. 1.0093714 seconds per second.

This setting allows you to choose which clock you use with the [Kronometer](https://github.com/StollD/Kronometer) plugin. It does nothing when Kronometer is not installed. More information about the different clock modes can be found [here](https://github.com/GregroxMun/aWhirligigWorld/wiki/Kronometer-Support).

# More Settings

I have no plans to add more settings to the file at the time. I may consider increasing the scope of the Homeworld Swap option to include Derbin, Valyr, and/or Lito, if there's any demand for it. If you have any requests for optional features that could be added, let me know!