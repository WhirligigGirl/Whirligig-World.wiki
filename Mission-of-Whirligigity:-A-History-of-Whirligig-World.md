![A book cover with a poor drawing of an ellipse-shaped, ringed planet, with two moons and two suns.](https://i.imgur.com/pYNpHdG.png)

*The first edition hardback cover of Mission of Gravity*.

The 1954 novel *Mission of Gravity*, is a science fiction story by Hal Clement. It first appeared in *Astounding Science Fiction* Between April and July in 1953. It describes the misadventures of the alien bug crew of the exploration raft *Bree*, and how they help the human crew of a starship parked in orbit retrieve the valuable information stored in a space probe on the surface of the rapidly spinning supermassive planet Mesklin.

![A gray, oblate planetoid.](https://i.imgur.com/xmwhdST.png)

In 2013, the first planet mod for Kerbal Space Program, *Krag's Planet Factory*, was released. It added several planets to the system, including the rapidly spinning, extremely dense dwarf planet *Inaccessible.* Inaccessible was an oblate spheroidal shape, and rotated so rapidly that landing on its equator was impossible--your orbital velocity would be so high you'd escape back off into space. The only way to land was to visit the poles. I, like many others, rushed to play the mod, and I, like many others, went to visit Inaccessible to try to land despite the centrifugal and coriolis forces.

It was in discussions of this object that I believe I first came across descriptions of Mesklin. It would be a couple years later that I found Mesklin again, on the [Worldbuilding Page of the Atomic Rockets website](http://www.projectrho.com/public_html/rocket/worldbuilding.php#mesklin). It contained a large chunk of worldbuilding from Hal Clement's essay, *Whirligig World*. After having read about this strange and incredible planet, I realized I'd love to have one in KSP. A proper one.

![The Starship Voyager entering orbit around an oblate planet](https://i.imgur.com/EdW88Tr.png)

I also encountered the idea of a spinning planet through the Star Trek: Voyager episode S6E12 "Blink of an Eye." It's still one of my favorites. Despite featuring a rapidly spinning planet (Kelemane's Planet), the story is more based upon the book *Dragon's Egg* by Robert Forward. The planet had a tachyon core, and thus due to temporal distortions, everything on the surface was happening at about 90000 times normal speed. One day per second, roughly, and 53 rotation periods in a minute. I had always assumed that the oblate shape of the planet was due to the authors thinking that it should be oblate if it's spinning 53 times a minute, but it occurs to me that perhaps, if you ignore the exact time scale the authors were using, this could explain why Voyager is always in the same part of the sky seen from the planet despite the rapid rotation. If the planet, minus any tachyon effects, actually does spin very rapidly compared to Earth (perhaps once every few hours), it would have that shape, and the altitude that Voyager is stuck at would be in a geostationary orbit. *Mumblemumble* causes it to match up despite the 100,000x time speed. But I digress.

In late August 2015 I had [started work](https://forum.kerbalspaceprogram.com/index.php?/topic/119870-wipkopernicus-alternis-kerbol-rekerjiggered-v03-redone-duna-and-laythe-and-tylo/) on [Alternis Kerbol Rekerjiggered](https://forum.kerbalspaceprogram.com/index.php?/topic/120246-14x-131-alternis-kerbol-rekerjiggered-v231-27-may-2018/), a reboot using the [Kopernicus](https://forum.kerbalspaceprogram.com/index.php?/topic/181547-161-2-backports-kopernicus-kittopiatech/) planetary system modification plugin of one of the earliest planet packs, Alternis Kerbol. It was my first real planet mod, and it still holds an important place in my heart. I got a lot of experience from working with AKR, and eventually I was able to work on other projects, including those with original art assets.

And I was not alone in my desire to see Mesklin in KSP, as it turns out my now-friend NovaSilisko had the same idea. In a [comment on the Kerbal Space Program forums](https://forum.kerbalspaceprogram.com/index.php?/topic/123271-if-you-could-redesignimprove-the-kerbol-system-what-would-you-do/&page=3&tab=comments#comment-2235122) in 2015, he described some alterations to the game's default Kerbol System that he'd like to make if he was still working on the game.

> New Planet: Mez
> * Super-Kerbin with rapid rotation period, [somewhat lens-shaped as a result](https://i.imgur.com/73z3z9F.png) (as later calculations of the properties of good old planet Mesklin suggested)
> * Thick atmosphere
> * Gravity at poles approaches 10-20g, gravity at equator only ~0.05g
> * Scale height of atmosphere varies accordingly, and grows very diffuse and stretched around the equator
> * ... which is annoyingly impossible with current systems unless the atmosphere can be rejiggered to work with non-spherical bodies (Dear ferram...)

On the Saturday before Christmas, 2017, I received *Heavy Planet: The Classic Mesklin Stories* from my cousin at my grandmother's party. *Heavy Planet* contained Mission of Gravity, Star Light, two short stories, and the essay *Whirligig World* in full. By that point, Mission of Gravity had been on my wishlist for a while, and I was so happy to receive it that I began reading it on the car ride home. I was immediately pulled into Clement's story, and the whole story was a *fantastic* read, I can not recommend it enough.

I had by that point become friends with NovaSilisko and we would occasionally discuss the possibility of using the Kopernicus plugin to recreate Mesklin in KSP, or even simulating it in [other projects](https://forums.tigsource.com/index.php?topic=66163.0). I would also discuss the problem quite often on the Kopernicus IRC chat, (this was before we had a Discord community). The biggest problem was the atmosphere, you can't make an oblate atmosphere in Kerbal Space Program, so the atmosphere would have to be a sphere surrounding the entire planet or limited to the polar region. The other problem is getting the shape right. As hinted at earlier, the shape of a real rapidly spinning body isn't an oblate spheroid (which is only the case for bodies with uniform density). In reality, the shape will be more lens like, with a sharp edge at the equator. In principle this edge should be more pronounced the further 

Ignoring the atmosphere problem and hoping it could one day be solved, on February 26th, 2017, I attempted to create Mesklin in KSP, dubbing the experiment "Whirligig World."

![A spaceplane in a high orbit around a gray, lens-shaped Mesklin.](https://i.imgur.com/EkKYvRX.png)

![A polar view showing the recessed polar region.](https://i.imgur.com/kwGDjiE.png)

The results were not pretty, but it didn't matter as long as it was functional!  
It was not functional.

As far as I was concerned, I'd failed.

I hadn't really worked as hard on it as I should have, though. There were a few bugs with it that are obvious in retrospect and the shape could have been fixed with a different heightmap. All was not lost.

Alas, I do not remember what drove me to create the *real* initial version of the Whirligig World planet mod. Those chatlogs are lost. What I *do* know is that some time during October 2017, I decided to try again at Whirligig World. I started from scratch, and instead of trying to replicate Mesklin faithfully, I had a *better* idea. *If you can't make an atmosphere work, why bother with it at all?*

I built Mesbin for the first time on October 9th, 2017. It was cloned from my [Tylo Space Program](https://forum.kerbalspaceprogram.com/index.php?/topic/163109-13x-no-longer-supported-here-alien-space-programs-10-take-ksc-and-push-it-somewhere-else/) mod, which modified Kerbin to be exactly the same as Tylo, but with a space center.

![A large, oblate Tylo](https://i.imgur.com/zHdvcaV.png)

This is the first screenshot of Mesbin, taken at 1:27 PM, October 9th, 2017. Its name is a portmonteau of Mesklin and Kerbin. It replaced Kerbin with an extremely large, massive super-Tylo with an equatorial bulge defined by a new heightmap. The first version of Mesbin's physical characteristics are quite different from their current version, with a different radius, oblateness, polar and equatorial gravities, and rotation period. It was after playing around with this thing, orbiting it a few times, and getting it to work graphically and physically at its most basic, that I first realized this planet could really work as a mod. (In retrospect I am very glad I didn't discover the SOI explosion bug this early, as I probably would have cancelled the project as a result.)

![A gray, heavily cratered Mesbin](https://i.imgur.com/Nedvq9e.png)

I gave it a new heightmap, new texture, and procedural craters, and the first version of Mesbin was complete! The original Mesbin was harder to get into orbit around (requiring nearly 4500 m/s of delta-v), but its larger radius meant that, since you started at a higher altitude, you'd be able to escape Mesbin from low orbit more easily.

![The Mun in orbit around Mesbin](https://i.imgur.com/JvN2OF3.png)

At this point, Mesbin orbited Kerbol where Kerbin used to, and still had both of Kerbin's moons. Whirligig World was still a side project at this point, as I had been focusing on updates to Alternis Kerbol Rekerjiggered.

![Wide boi title screen](https://i.imgur.com/vmqgbci.png)

I soon decided to customize the Mesbin system further. By 9 O'clock I had the Derbin system (Derbin = Kerbin + Dirt or Durr or whatever) mocked up, with "Dermun" and "Derminmus," mere clones of Kerbin's moons orbiting it, and with two moons orbiting Mesbin as well. The Mercury-sized "Gramun" and the Kerbin clone "Kerbmun."

![A brown version of Kerbin orbiting Mesbin](https://i.imgur.com/S4dx0wK.png)

At first, Kerbmun was a clone of Kerbin with all the foliage removed.