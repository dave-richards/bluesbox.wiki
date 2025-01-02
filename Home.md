Welcome to the Blues Box wiki!

# Introduction

The purpose of this project is to design, develop and release a Blues
guitar-oriented multi-effects unit.  It will draw heavily upon the legacy of
excellent guitar effects circuits that have been developed over the past seven
(or so) decades.  The Blues Box will identify a set of high-quality effects
circuits for inclusion 

The selected circuits will be collected and the schematics captured into KiCAD.
They will be laid out, routed and a series of PCBs will be designed.  Their
Gerbers will be generated and made available through the bluesbox repository.

The project will design a custom chassis/enclosure for the unit.  All pedals
will be installed within the chassis.  The design will be made available as a
3D CAD model.  Space will be made available for kit designers to apply their
individual logo on the enclosure.

A pair of documents will be written. The first is geared towards kit builders.
It will explain how to properly assemble the Blues Box. It will include both
assembly instructions and troubleshooting tips. All test points will be
documented. It will include all schematics. When a PCB allows for different
versions of a circuit to be created, the document will explain how to asemble
each variant. A second document will be written that is geared towards
guitarists (users) explaining how to use each of the individual effects and the
unit as a whole. 

Most of the circuits will be purely analog. A few mey include digital
components (such as delay or reverb), but their controls will be analog. No DSP
or microcontroller circuits are intended for use in the Blues Box.

All resultant work products will be released openly through this github site.
The intent is that effect kit companies will provide kits that hobbyists can
purchase and use to assemble their own Blues Box.  Companies may also sell
pre-built units for those that do not wish to (or are unable to) assemble their
own.

# Background

I am Dave Richards and I am a blind Blues guitarist.  I have spent many years
refining my guitar rig. I have found a number of guitars and amps that I enjoy
using. The problem that has existed throughout my exploration has been my
inability to find a set of guitar effects that I can use effectively.

There are many excellent guitar effects units available today.  Unfortunately,
most of them are not accessible to the blind. Consider that multi-effects units
these days almost universally use LCD displays and/or touchpads. These are
visual aids and are, unfortunately,useless to blind users. None that I am aware
of provide voice assistance, for example. This is unsurprising. Most musicians
are not blind.  For the few of us that do exist, modern multi-effects units are
largely unusable.

The BOSS ME- line is a refreshing exception. Each of the control parameters are
accessible via manual knobs and switches.  No menu-diving is necessary.  It is
not a perfect solution, of course. It is a heavily effect laden product.  There
is a lot of multiplexing of effects on controls. As is common with BOSS
multi-effect units, the ME- exposes its internal DSP architecture to the user.
It takes time to learn, but can be done. What it lacks is the orthoginality of
a sequence of analog effects, which is easier to understand and memorize.

There are some products available, like the Sonicake Twiggy or some of the
Keeley workstations, that both provide some excellent Blues-oriented effects
and are accessible to the blind. Unfortunately, they are not designed to be
complete solutions.  Instead, they are designed to sit side-by-side with other
effects on a pedalboard. This is understandable, but limits their utility.

One might argue that the modern pedalboard would be the perfect solution for
the blind. I have not found this to be true. Pedals come in different shapes
and sizes.  They may be laid out logically, but the distances between stomp
switches are not equally-spaced. Nor are they always of the same height. Using
velcro to adhere the effects to the board is also problematic. It is not
difficult to disconnect them accidentally during movement. This is one
advantage that many multi-effects units have over pedalboards. They are a
single integrated unit. They will not come apart when moved. They are also
regularly-spaced.

Thus, the Blues Box is an attempt to create a blind-accessible Blues guitar
multi-effects unit. One that even I can use!

# Guidelines

Every engineering project is an exercise in compromise.  Trade-offs must be
made in terms of circuit design, component selection, etc.  We need a model for
making these trade-offs.

Each decision can be viewed through  the lens of the formula: return = vvalue /
cost. Our goal is to maximize the return. Unfortunately, although cost may be
objective, value is not. This does not make the formula unuseable, however.
Consider a simple example of stomp switch selection. One can compare three
candidate switches and rate them in ascending order of value (quality).  One
can then compare the costs of the various options and ask whether the quality
of each switch justifies the increased cost.  At some point one would conclude
that the marginal value increase does not justify the marginal cost increase.
It is at this point we would make our component selection.

A second selection criteria is the 80/20 rule.  We recognize that a product
will never satisfy 100% of potential customers.  There are many reasons why
this may be true. Perhaps the customer is a professional musician and wants
complete control over the effects selected, the order of the signal chain, etc.
In this case, the Blues Box may be too constraining.  On the other end of the
spectrum, there may be customers that cannot afford something as large as the
Blues Box.  They may be building their rig one pedal at a time (which is not a
bad approach).  In such cases (the 20%) these customers will not be satisfied
with the Blues Box.  The goal is to focus on the 80%, those that can be.  .
For example, I am blind. I will never be satisfied with a visual guitar tuner.
Thus, In my case, the marginal return will always be 0.  But if 80% of the
potential customers want  a guitar tuner, then the Blues Box should probably
include one.

Applying these guidelines requires both good engineering judgement and
intellectual honesty. The Blues Box can never be everything to everyone.  There
will always be compromise. The goal is to produce the highest value product at
the lowest cost that satisfies 80% of potential customers' needs.

# Effect Types

The first thing that needs to be  determined is which, of the many available
guitar effects, are both appropriate for, and sought after by Blues guitarists.
There is a strong affinity amongst Blues guitarists towards  vintage guitars,
pickups, amps and effects. This is natural. Guitarists often attempt to emulate
the tone of their heroes. This tendency is demonstrated by the effects they
utilize.

In his article [Must-have Guitar Pedals for
Blues](https://www.sweetwater.com/insync/must-guitar-pedals-blues/), Paul
Kobylensky  (Sweetwater),  introduces some of the effects commonly used by
Blues guitarists.

In his YouTube video, [Blues Pedalboard Tips for
Beginners](https://www.youtube.com/watch?v=TMyR4qoDIis&t=10s), Chris Harvey
shares his wisdom on the subject. He also includes some nice sound clips of the
Ibanez Tube Screamer, Klon Centaur and Nobels ODR-1 overdrive pedals.

In a pair of articles, [The best guitar pedals for the
blues](https://happybluesman.com/best-guitar-pedals-blues/), and, [7 types of
overdrive pedal for killer blues
Tones](https://happybluesman.com/best-overdrive-pedals-blues/), Aidan, the
Happy Bluesman, dives deeply into the subject of Blues guitar effects and, more
specifically, overdrive pedals.  .

In his video, [How To Get Any Blues
Tone](https://www.youtube.com/watch?v=5HTnm5iITrI), Josh Scott (JHS Pedals)
goes into the history of guitar Blues music and explains how several pedals can
be used to create these classic tones.

Mason Maringella (Vertex Effects),  recommends specific products for different
effect types in his video, [The Best Pedals You'll Ever
Play](https://www.youtube.com/watch?v=WrpJi6gtHoA).

The TrueFire guitar blog article, [16 Guitar Effects Pedals Every Guitar Player
MUST
Have](https://blog.truefire.com/guitar-gear/16-guitar-effects-pedals-you-must-have-2023/?utm_term=&utm_campaign=TrueFire+-+Performance+Max+-+Black+Friday+2024+-+Top+Markets&utm_source=adwords&utm_medium=ppc&hsa_acc=9589530031&hsa_cam=21861702872&hsa_grp=&hsa_ad=&hsa_src=x&hsa_tgt=&hsa_kw=&hsa_mt=&hsa_net=adwords&hsa_ver=3&gad_source=1&gclid=Cj0KCQiAsaS7BhDPARIsAAX5cSAwkA1L11_QKk2dHrgL2ZKFV5vzrEJqH0iB14EjhOf2-kTgftUH6PgaAvHBEALw_wcB),
provides an excellent introduction to the different effect types, along with
specific pedal recommendations.

The Wikipedia article, [Effects
Units](https://en.wikipedia.org/wiki/Category:Effects_units), provides a broad
introduction to guitar effects, in general, not specific to those used by Blues
guitarists.

The following sections summarize the effect types recommended in the above
articles/videos. These are the "candidate" effects for the Blues Box. Not every
effect type may be included. Some effect types, (such as overdrive), may have
more than a single instance. The decision as to which effect types, and how
many instances of that type, will be included will solidify as the design
develops.

## Boost

A boost effect (or booster) is primarily a signal amplifier.  A boost that does
not modify the frequency spectrum of the original signal is known as a "clean
boost". Many clean boost pedals exist and have appeared on artists'
pedalboards.

Other boost effects were designed to modify the signal (in addition to
amplifying it).  This was done to address tonal differences between guitars and
amplifiers. A famous class of this type of effect is the "treble booster".

The Wikipedia article, [Treble
booster](https://en.wikipedia.org/wiki/Treble_booster) discusses a number of
popular early treble boosters.

The boost effect has been used in many musical genres, including the Blues.

Mason Maringella (Vertex Effects) does a deep-dive on boost pedals in his
video, [A Complete Guide to Boost
Pedals](https://www.youtube.com/watch?v=C0_WGLIKtNg).

Josh Scott (JHS Pedals) explores the use of boost pedals in his video, [Why You
NEED Boost Pedals](https://www.youtube.com/watch?v=Evm2mvQSRH4&t=107s).

Scott Wampler (Wampler Pedals) goes into the circuits behind boost pedals in
his video, [Boost Pedals (Explained in
Depth)](https://www.youtube.com/watch?v=rWH_4nVvyy0).

Aidan, the Happy Bluesman, introduces the different types of boost pedals in
his article, [Which boost pedal is right for
you?](https://happybluesman.com/which-boost-pedal-right/).  He then goes on to
make specific recommendations for boost pedals in his article, [Boost pedals: a
bluesman's buying guide](https://happybluesman.com/boost-pedals-buying-guide/).

## Buffer

A Buffer is usually a unity-gain amplifier circuit that presents a high
(~1M&#x03C9;) input impedance and produces a low (~100&#x03C9;) output impedance.

In the video, [What Does A Buffer Do For Your
Guitar?](https://www.youtube.com/watch?v=c1Yq9Zp0Dwc), Josh Scott (JHS
Pedals)--in his usual humorous manner--explores the use of buffer pedals in
effect signal chains.

Mason Maringella (Vertex Effects), discusses the use of buffer pedals in his
video, [What makes a GREAT
buffer?](https://www.youtube.com/watch?v=W3FA3Bl90g8) He also adresses where
buffers should be used in his video, [Where To Place Buffers In Your
Rig](https://www.youtube.com/shorts/KbDZW_Bpsxo)

## Chorus

In the Native Instruments Blog article, [What is the chorus effect? How to add
depth and texture to your
music](https://blog.native-instruments.com/chorus-effect/), it describes the
chorus effect as follows: The chorus effect is an audio processing technique
that creates a richer, fuller sound by blending multiple copies of an original
signal with slight pitch and timing variations. The result is a sound that
resembles multiple instruments or voices playing in unison, with a bit of
shimmer and thickness.

Although chorus is not used heavily in the Blues, it has become a nice
adornment utilized by some artists. A Blues-oriented pedalboard could probably
survive without a chorus effect, it is considered a nice addition to the modern
Blues pedalboard.

## Compressor

The Pedaltown article, [Compressor pedal: what is the use and how does it
work?](https://pedaltown.nl/en/compressor-pedal-what-is-the-use-and-how-does-it-work),
provides an excellent introduction to the compressor effect.

One of the key benefits of a compressor is its ability to "even out" pick
attack.  In this manner, the compressor is a convenience pedal that makes ones
tone more regular and professional-sounding.  This is demonstrated in a lot of
country music where compressors are a staple. The compressor is present both on
pedalboards and in the studio. Because compressors often act as limiters, they
are also present in broadcasting where they are used to ensure that the source
signal does not exceed the valid radio spectrum.

Counterintuitively, Blues music is largely focused on subtle emotive picking.
Thus, the Blues guitarist would not seem to benefit from a compressor. Another
benefit of  a properly-configured compressor, however, is its ability to
increase sustain. It is this latter attribute that usually attracts Blues
guitarists to compressor pedals.

## Delay

The Wikipedia article, [Delay (Audio
Effect)](https://en.wikipedia.org/wiki/Delay_(audio_effect)), introduces the
use of "delay" in music production. It explores the different technologies that
were employed over the years to create the effect. They cumulated in the modern
digital delay pedals of woday.

The delay is capable of creating vast musical soundscapes.  Multiple taps,
extended delay buffers and added modulation have resulted in amazingly dense
productions, and has been used in many musical genres.

The use of delay in the Blues, however, has generally been limited to more
subtle effects. A common use has been that of the slapback delay.  In this
configuration, a short delay of approximately 60ms to 250ms is used to create a
very short echo. It produces a thickened sound, and is often inserted before
a reverb effect.

Both vintage analog and modern digital delay pedals may be used with great
success in the Blues, but the capabilities of modern digital delays may go
beyond the needs of many Blues artists.

## EQ

The Wikipedia article, [Equalization
(audio)](https://en.wikipedia.org/wiki/Equalization_(audio)), introduces many
types of equalizers. The use of equalization in sound production/reproduction
is legion.  Entire books could be written on the subject, and would be beyond
the scope of this introduction.  Our focus on equalization is constrained to
its use in guitar, pedal and amp circuits.

It is important to recognize that equalization is used extensively by
guitarists. The electric guitar's single-knob tone circuit, for example, is
just the beginning of its use.  (Unsurprisingly, there are various guitar tone
circuits used in guitars, today.) Later in the signal chain we encounter many
other equalizers. Effect pedals often provide their own tone-shaping circuits
controlled by one or more knobs.  The amplifier, itself, usually provides
additional tone-shaping through its 3-knob, or in some cases 4-knob, tone
stack.  Older amps even used a single knob tone circuit (similar to that used
by guitar tone circuits). Thus, tone shaping through some form of equalization
circuit is virtually ubiquitous.

The graphic equalizer is also commonly used by guitarists.  They are often
available as separate pedals, but some amps actually provide built-in versions.

The parametric equalizer is also routinely employed by guitarists.
Anti-feedback circuits are such examples of parametric equalization, used to
avoid feedback that results when hollow-body guitars resonate in response to
amplified signals.

In his video, [Why You Need an EQ
Pedal](https://www.youtube.com/watch?v=foK6OfdEve0) Josh Scott (JHS Pedals)
explores the various uses of the EQ pedal.

Michael Banfield demonstrates how he uses an EQ pedal in his video, [My 10
Favourite Ways to Use an EQ
Pedal](https://www.youtube.com/watch?v=oSuK0TVfWtA).

## Fuzz

Fuzz is a type of distortion effect.  In the Blues context, it was initially
made popular by Jimi Hendrix, but has been used extensively ever since.  The
Wikipedia article, [Distortion
(music)](https://en.wikipedia.org/wiki/Distortion_(music)), includes a section
on the history of the fuzz effect.

## Overdrive

The Wikipedia article, [Distortion
(Music)](https://en.wikipedia.org/wiki/Distortion_(music)), explores the use of
distortion effects in music. Wikipedia also attempts to enumerate these
distortion pedals in the article, [List of distortion
pedals](https://en.wikipedia.org/wiki/List_of_distortion_pedals).

Overdrive is one form of distortion effect.  It attempts to re-create the
distortion that occurs when the pre-amp stage of an amplifier is saturated.
Overdrive is used extensively in the Blues. In fact, it is used to create the
"edge of breakup" sound common in the Blues.

Josh Scott (JHS Pedals) explores the history of distortion pedals in his video,
[History Of Guitar Distortion ](https://www.youtube.com/watch?v=XTGmfsKHcXo).
He further investigates the different types of overdrive pedals in his video,
[Understand The Types Of Overdrive Pedals On The
Market](https://www.youtube.com/watch?v=8wVShbGe4pk).

## Reverb

The Wikipedia article, [Reverb
Effect](https://en.wikipedia.org/wiki/Reverb_effect), discusses the use and
types of the reverberation effect in music.

The reverb is a staple in Blues music. It is commonly built into amplifiers
utilized by Blues artists.  It is also available in pedal form and is commonly
found on Blues guitarist pedalboards everywhere.  It is usually considered an
"always on" effect. Although it is used in many musical genres, it is
considered a mandatory effect in the Blues.

## Rotary

The Wikipedia article, [Leslie
Speaker](https://en.wikipedia.org/wiki/Leslie_speaker), explores the origins of
the rotary effect.

## Tremolo

The Wikipedia article, [Tremolo (electronic
effect)](https://en.wikipedia.org/wiki/Tremolo_(electronic_effect)), discusses
the use of the Tremolo effect in music.

Josh Scott (JHS Pedals) offers his wisdom on the tremolo effect in, [What is
Tremolo & How To Use It? (Keeley Zoma, BOSS TR-2, Z-Vex Seek Trem,
DeArmond)](https://www.youtube.com/watch?v=kYddI9G61ZE)

## Tuner

## Uni-Vibe

The Wikipedia article, [Uni-Vibe](https://en.wikipedia.org/wiki/Uni-Vibe),
introduces the uni-vibe effect.

In the video, [What Is Univibe and How To Use
It!](https://www.youtube.com/watch?v=P-1yQm2cj20), Josh Scott (JHS Pedals),
explores his personal journey of  discovering   the uni-vibe effect.  He
enumerates many of his favorite uni-vibe pedals and provide sound clips for a
number of them.

## Wah-Wah

The Wikipedia article, [Wah-wah
pedal](https://en.wikipedia.org/wiki/Wah-wah_pedal), introduces the Wah-Wah
pedal.

# Effect Order

A necessary aspect of the Blues Box design will be to determine the order of
the effects in the "signal chain".

There are a number of YouTube videos that explore the question of how effects
should be ordered on a pedal board. They include, [How to Set up a Pedal Board
(Easy Step-by-Step Guide)](https://www.youtube.com/watch?v=f2VdAkerfNQ),
[Guitar Effects Pedal Order
Explained](https://www.youtube.com/watch?v=S_M0fkFisKo), [How to order guitar
pedals effects in signal chain](https://www.youtube.com/watch?v=kY7c-AjQkmw),
and Mason Maringella's (Vertex Effects), [Effects Pedal Order
Explained](https://www.youtube.com/watch?v=3lEZb9MZC1c).  He goes on to
recommend [The BEST Way To Stack Your Overdrive Pedals
](https://www.youtube.com/shorts/37SKtKtG4VE).

Based on the above recommendations,The Blues Box will order its effects as
follows:

- Tuner
- Fuzz
- Wah-Wah
- Input Buffer
- Uni-Vibe
- Compressor
- Overdrive
- Boost
- EQ
- FX Loop
- Tremolo
- Rotary
- Chorus
- Delay
- Reverb
- Output Buffer

This is only an approximation. The "proper" order of overdrive and/or boost
pedals, for example, is contraversial. Similarly, given how delays and reverbs
are used in the Blues, guitarists may prefer to order either before the other.
. The good news is that routing circuits can be used for re-ordering effects in
the signal chain when a single order is contested. This flexibility does,
however, come at a price, i.e., increase design complexity and cost.

# Design Resources

## Building Blocks

### Belton Accutronics BTDR-2H Medium Decay Reverb

- `design/accutronicsreverb.com/btdr2.pdf`

### Holtek HT8955A Digital Reverb IC

- `design/holtek.com/HT8955A.PDF`

### Princeton Technologies PT2399 Echo Processor

- `design/princeton.com/PT2399-s.pdf`

### Spin Semiconductor FV-1 Digital Reverb IC

- `design/spinsemi.com/fv-1.pdf`

## Kits

- [Aion FX ](https://aionfx.com/)
- [AMZ FX](https://www.musiq.com/)
- [ANALOG ALCHEMY](https://www.diystompboxes.com/analogalchemy/)
- [Analog Is Not Dead](https://www.analogisnotdead.com/)
- [B.Y.O.C. (Build Your Own Clone) Effects Kits](https://www.axeandyoushallreceive.com/brands/byoc-kits)
- [CopperSound Pedals](https://www.coppersoundpedals.com/)
- [ElectroSmash - Electronics for Audio Circuits](https://www.electrosmash.com/)
- [EffDub Audio](https://effdubaudio.com/)
- [EffectPedalKits ](https://effectpedalkits.com/)
- [Experimentalists Anonymous](https://www.experimentalistsanonymous.com/diy/Schematics/)
- [Fuzz Dog's Pedal Parts](https://shop.pedalparts.co.uk/)
- [General Guitar Gadgets](https://generalguitargadgets.com/)
- [GEOFX](http://geofex.com/)
- [DIY GUITAR PEDALS / STOMPBOXES / PCB](https://guitar-electronics.eu/en_US/c/KITs-PCBs/)
- [GuitarPCB](https://guitarpcb.com/)
- [Das Musikding ](https://www.musikding.de/startseite_1)
- [PCB Guitar Mania](pcbguitarmania.com)
- [Pedal Parts Australia](https://www.pedalpartsaustralia.com/)
- [PedalPCB.com ](https://www.pedalpcb.com/)
- [runoffgroove.com ](https://www.runoffgroove.com/)
- [StompBoxParts](https://stompboxparts.com/kits/)
- [Tayda Instruction Center](www.taydakits.com)
- [Zepplin Design Labs](https://zeppelindesignlabs.com/)

## Articles

- [Analog Is Not Dead: Circuit Analysis : the Boss BD2](https://www.analogisnotdead.com/article25/circuit-analysis-the-boss-bd2)
- [Doctor Pedal - Pedal Effects Dissected](https://neatcircuits.com/doctor_pedal.htm)
- [ElectroSmash - Big Muff Pi Analysis](https://www.electrosmash.com/big-muff-pi-analysis)
- [ElectroSmash - Dallas Rangemaster Treble Booster Circuit Analysis](https://www.electrosmash.com/dallas-rangemaster)
- [ElectroSmash - Dunlop Crybaby GCB-95 Circuit Analysis.](https://www.electrosmash.com/crybaby-gcb-95)
- [ElectroSmash - Fuzz Face Analysis](https://www.electrosmash.com/fuzz-face)
- [ElectroSmash - Klon Centaur Analysis](https://www.electrosmash.com/klon-centaur-analysis)
- [ElectroSmash - MXR Dyna Comp Analysis](https://www.electrosmash.com/mxr-dyna-comp-analysis)
- [ElectroSmash - PT2399 Analysis](https://www.electrosmash.com/pt2399-analysis)
- [ElectroSmash - Tube Screamer Circuit Analysis](https://www.electrosmash.com/tube-screamer-analysis)
- [ElectroSmash - You Can Build the Perfect Germanium Fuzz](https://www.electrosmash.com/germanium-fuzz)
- [Guitar Effects FAQ](http://www.geofex.com/effxfaq/fxfaq.htm)
- [wamplerpedals.com: How to design a basic overdrive pedal circuit](https://www.wamplerpedals.com/blog/latest-news/2020/05/how-to-design-a-basic-overdrive-pedal-circuit/)

StewMac offers the following series of articles on guitar wiring:

- [Understanding Guitar Wiring: Introduction](https://www.stewmac.com/video-and-ideas/online-resources/learn-about-guitar-pickups-and-electronics-and-wiring/understanding-guitar-wiring/?srsltid=AfmBOopBa32aZ90OqSxsKwji4Y7BlrcbARDH1ZFdFRnFYWJNs-xC-gr4)
- [Understanding Guitar Wiring, Part 1: How a magnetic pickup works](https://www.stewmac.com/video-and-ideas/online-resources/learn-about-guitar-pickups-and-electronics-and-wiring/understanding-guitar-wiring-part-1-how-a-magnetic-pickup-works/?srsltid=AfmBOoo0B4Mjhp5hxJkBSrqFXcsq8-JpdaoW8voT0i_BJN7EYdVly-sr)
- [Understanding Guitar Wiring, Part 2: What is a potentiometer, how does it work?](https://www.stewmac.com/video-and-ideas/online-resources/learn-about-guitar-pickups-and-electronics-and-wiring/understanding-guitar-wiring-part-2-what-is-a-potentiometer-how-does-it-work/?srsltid=AfmBOoqVhpxXbcGKQ5dU9MF_dlqVoCnF3r_vI1yvOcA7YX1Nkom5ivFl)
- [Understanding Guitar Wiring, Part 3: How is a volume pot wired?](https://www.stewmac.com/video-and-ideas/online-resources/learn-about-guitar-pickups-and-electronics-and-wiring/understanding-guitar-wiring-part-3-how-is-a-volume-pot-wired/?srsltid=AfmBOopRcRISTfViunQ4c_hUNSCg6YwQoyU7nB5fhIniLwUDWghq9caS)
- [Understanding Guitar Wiring, Part 4: What is a capacitor and how does it work?](https://www.stewmac.com/video-and-ideas/online-resources/learn-about-guitar-pickups-and-electronics-and-wiring/understanding-guitar-wiring-part-4-what-is-a-capacitor-and-how-does-it-work/?srsltid=AfmBOopxbR_d9j9XShsjLW0fE7Y_xklQOppQIods4drRG3V9dmby0V1G)
- [Understanding Guitar Wiring, Part 5: Selector Switches](https://www.stewmac.com/video-and-ideas/online-resources/learn-about-guitar-pickups-and-electronics-and-wiring/understanding-guitar-wiring-part-5-selector-switches/?srsltid=AfmBOophelJ8zEJTMWN4BxwIGjXrC6HuqikSQ-As8JIsJCd2ggjXqQaT)
- [Understanding Guitar Wiring, Part 6: Mini toggle switch and push-pull pot basics](https://www.stewmac.com/video-and-ideas/online-resources/learn-about-guitar-pickups-and-electronics-and-wiring/understanding-guitar-wiring-part-6-mini-toggle-switch-and-push-pull-pot-basics/)
- [Understanding Guitar Wiring, Part 7: Output Jacks](https://www.stewmac.com/video-and-ideas/online-resources/learn-about-guitar-pickups-and-electronics-and-wiring/understanding-guitar-wiring-part-7-output-jacks/?srsltid=AfmBOop38k7VEJULC87A7V5vtktKfBnuI4MyB6IBU5MT9ZFnR9BgZK_d)
- [Understanding Guitar Wiring, Part 8: Grounding and Shielding](https://www.stewmac.com/video-and-ideas/online-resources/learn-about-guitar-pickups-and-electronics-and-wiring/understanding-guitar-wiring-part-8-grounding-and-shielding/?srsltid=AfmBOoq890eTQw63ZZ-DyZz-_HgRJCaxIyOFH6Co37VaPKHSNJmix7VZ)
- [Understanding Guitar Wiring, Part 9: Impedance and impedance matching](https://www.stewmac.com/video-and-ideas/online-resources/learn-about-guitar-pickups-and-electronics-and-wiring/understanding-guitar-wiring-part-9-impedance-and-impedance-matching/?srsltid=AfmBOoo7p8v85VXdfm5bKcXiHDc89rtCNGW0eXP5_ADaHogB4wsrPvwM)
- [Understanding Guitar Wiring, Part 10: Wiring Glossary](https://www.stewmac.com/video-and-ideas/online-resources/learn-about-guitar-pickups-and-electronics-and-wiring/understanding-guitar-wiring-part-10-wiring-glossary/?srsltid=AfmBOooUFL4nOWVo0AhgqogFSo6TFaDjXXVtTOGI1ffLQWPRoEzF2sTD)
- [Understanding Guitar Wiring, Part 11: Sample Diagrams](https://www.stewmac.com/video-and-ideas/online-resources/learn-about-guitar-pickups-and-electronics-and-wiring/understanding-guitar-wiring-part-11-sample-diagrams/)

## Forums

- [DIYstompboxes.com](https://DIYstompboxes.com)
- [Music Electronics Forum](https://music-electronics-forum.com/)

## Videos

- [Guitar Pedal Circuit Deep Dives](https://www.youtube.com/playlist?list=PLCzwfVTc1jWR8op4eNMrXzyGWwgaxlhs4)

# Pedals

## Boost

### Alembic Stratoblaster Booster

- `design/experimentalistsanonymous.com/OOP Japanese Electronics Book/alembic-boo-pcb.gif`
- `design/experimentalistsanonymous.com/OOP Japanese Electronics Book/alembic-fet-booster.gif`
- `design/generalguitargadgets.com/sbb`

### Black Hawk Booster

From `https://effectpedalkits.com/shop/black-hawk-booster-kit/:`

The Black Hawk Booster is a discrete MosFETeffect pedal that delivers a maximum
of 30dB of ultra-clean gain with a minimum tone coloration. One of the best
features of the Black Hawk Booster is its high input impedance: with almost
5MΩ, you can use it at any place in your pedalboard, specially in front of any
device you want to avoid to load. The Black Hawk Booster doesn’t produce any
distortion on its own, but is great to place in front of an amp and push it
naturally into distortion.

This pedal only has one external knob: with the Boost potentiometer you can set
the amount of gain of the pedal. And in case you need to lower your volume,
just turn it towards the minimum and the Black Hawk Booster will act an as
attenuator! The internal trimmer can be set to adjust the overall gain volume
of the circuit, and once the sweet spot has been found it’s better to let it
fixed.
	
- `design/effectpedalkits.com/black-hawk-booster-kit-building-manual.pdf`

### BOSS FA-1

From `https://diyeffectspedals.com/pedal-kits/boss/boss-fa-1-fet-booster/:`

The Boss FA-1 FET Booster is a guitar effects pedal that can add extra gain to
your guitar signal, and can also help to shape the tone of your guitar. It
features a FET (field-effect transistor) gain stage, which can add a warm and
natural-sounding distortion to your guitar tone.

The pedal has bass & treble controls that allow you to adjust the EQ of your
guitar signal, and a level control that can increase or decrease the overall
volume of the pedal. The FA-1 FET Booster is a great choice for guitarists who
want to add some extra volume to their sound, without sacrificing clarity or
tone.

- `design/aionfx.com/prism`
- `design/experimentalistsanonymous.com/Distortion Boost and Overdrive/BOSS FA1.png`

### Brian May Treble Booster

- `design/experimentalistsanonymous.com/Distortion Boost and Overdrive/Brian May Treble Booster.jpg`
- `design/generalguitargadgets.com/geb_may`

### B.Y.O.C. MOSFET Boost

From `https://www.axeandyoushallreceive.com/product/byoc-mosfet-boost-pre-built-pedal:`

The BYOC MOSFET Boost kit is based on the same circuit that the Zvex SHO is
based on, but this one allows you to control both the gain and the volume.

A MOSFET boost, has nice tight low end and adds some sparkle to your tone, but it isn't as inherently clean as most people assume. The volume control on most MOSFET-based boosts is actually the gain control. The BYOC MOSFET Boost lets you dial in how dirty you want it and control the actual amount of boost as well. Approximately 25dB of boost at max gain setting (about 15dB when set clean).

- `design/byoc/mosfetboostinstructions.pdf

### Dallas Arbiter Rangemaster 

From `https://effectpedalkits.com/wp-content/uploads/manuals/rangemaster-treble-booster-kit-building-manual.pdf:`

The Dallas Rangemaster is the most famous treble booster effect
pedal, and it was the first pedal of its kind. This effect pedal was
responsible from some of the most famous ’70 rock tones: Eric Clapton
in Cream, Jimmy Page in Led Zeppelin or Brian May in Queen. Unlike
other treble boosters, the Rangemaster has a really sweet sound
thanks to its germanium transistor. To avoid any polarity issue with
your other pedals, in this circuit we’ve used a negative ground. That
means that you’ll get the same tone from your Rangemaster Treble
Booster and power it from a standard negative power supply, instead
of having to use an isolated positive power supply!
The Rangemaster Treble Booster only has one knob, but it’s more than
enough to create a wide tone palette. As the pedal is touch-responsive,
you can get a whole new tone simply by rolling back your guitar’s
volume knob! While it had its origin on the need for boosting the high
frequencies in the typical dark British amp sounds, now the
Rangemaster Treble Booster is really useful to get a brighter tone and
avoid any highs loss present in long wires.

- `design/aionfx.com/radian`
- `design/effectpedalkits.com/rangemaster-treble-booster`
- `design/generalguitargadgets.com/geb_rm`
- `design/guitarpcb.com/2023-NostalgiTone-Singles-70s-Boost.pdf`

The Austin Treble Blaster is a "workalike" clone of the Dallas Rangemaster. It
is described in [Technical description of the Dallas Rangemaster and how to
build it.](http://www.geofex.com/Article_Folders/Rangemaster/atboost.pdf)

- `design/geofex.com/atboost.pdf`

### Dan Armstrong Red Ranger

- `design/generalguitargadgets.com/rgr`

### EHX LPB-1

From `https://www.ehx.com/products/lpb-1/:`

Linear Power Booster

Provides boost and definition, and improves the gain and saturation of your
amp!

- `design/generalguitargadgets.com/cb1`

### EHX Screaming Bird

- `design/guitar-electronics.eu/Screaming-Bird-ENG.pdf`

### Keeley Katana

From `https://aionfx.com/project/muramasa-jfet-boost/:`

The Muramasa JFET Boost is an adaptation of the Keeley Katana, a two-stage JFET
boost that was originally released in 2005, the second commercial product from
Keeley Electronics after the Keeley Compressor. However, the circuit itself
dates a little earlier to 2000, when Robert Keeley collaborated with Legendary
Tones to create a pedal called the Time Machine Boost. The “modern” side of the
TMB is nearly identical to the Katana, but without the Boost switch.

The pedal itself is fairly simple, using two cascaded JFETs powered by an 18V
charge pump. The first JFET is capable of pushing the second into clipping,
particularly when Boost mode is engaged.

There have been two major versions of the Katana. Version 1 used the 2N5484 or
2N5458 JFETs, while version 2 uses J201s. While the basic schematic is the
same, nearly all of the component values are different in V2. The provided
parts list shows the values for V1, while the V2 values are shown in the
“Notes” column where applicable.

The JFETs used in the original Katana Boost are not currently manufactured in
through-hole format. Extra pads have been provided if you want to use
surface-mount JFETs (part number MMBFJ201 or MMBF5484 are still in production;
the 2N5458 has no current SMD substitute). Aion FX also offers pre-soldered
MMBFJ201s on adapter boards if you find surface-mount parts intimidating. See
build documentation for more details.

The Muramasa allows the boost switch to be configured to boost either stage
(but not both at once). Otherwise, it’s identical to the stock Katana Boost.

- `design/aionfx.com/muramasa`
- `design/effectpedalkits.com/samurai-booster-kit-building-manual.pdf`
- `design/pcbguitarmania.com/Samurai-V2.pdf`
- `design/pedalparts.co.uk/Samurai-Sword-1v1-Building-Docs.pdf`

### MXR MicroAmp

From `https://store.generalguitargadgets.com/products/mxr%E2%84%A2-microamp-replica-complete-kit:`

This kit is a MXR Micro Amp Replica. Includes all the parts and materials you
need to build one, including the PCB. It is a great sounding simple, clean
booster

- `design/generalguitargadgets.com/mamp`
- `design/guitar-electronics.eu/MC401-ENG.pdf`
- `design/pedalpcb.com/meb`

### NostalgiTone Ascension Boost

- `design/guitarpcb.com/2023-NostalgiTone-Singles-Ascension-Boost.pdf`

### NostalgiTone PreAmp Boost

- `design/guitarpcb.com/2023-NostalgiTone-Singles-PreAmp-Boost.pdf`

### Orange (& Apollo) Tone Booster

- `design/generalguitargadgets.com/geb_orange`

### Pad Down Box (Volume Pedal)

- `design/generalguitargadgets.com/paddownbox`

### Stage 3 Booster

- `design/guitarpcb.com/BD_Stage-3-Mini.pdf`

### Vox Treble Booster

- `design/generalguitargadgets.com/geb_vox_tb`

### Xotic AC/RC Booster

- `design/aionfx.com/malacandra`
- `design/guitar-electronics.eu/aC-BOOSTER-ENG.pdf
- `design/guitar-electronics.eu/RC-BOOSTER-ENG.pdf

### Xotic EP Booster 

- `design/aionfx.com/ephemeris`
- `design/guitar-electronics.eu/EP-BOOSTER-ENG.pdf`

### Xotic Super Clean & Super Sweet

- `design/aionfx.com/xanthus`

## Buffer

#### BJT Buffer

- `design/generalguitargadgets.com/buffer-bjt`

### IC Buffer

- `design/generalguitargadgets.com/ic-buffer`
- `design/generalguitargadgets.com/dual-ic-buffer`

#### JFET Buffer

- `design/generalguitargadgets.com/-buffer-jfet`
- `design/pedalpcb.com/buffer`

#### Op Amp Buffer

- `design/effectpedalkits.com/opamp-buffer>

## Chorus

### BOSS CE Chorus Ensemble

- `design/aionfx.com/azure`
- `design/byoc/analogchorusinstructions.pdf`
- `design/byoc/lilchorusinstructions.pdf`
- `design/experimentalistsanonymous.com/Chorus/Boss CE-1.gif`
- `design/experimentalistsanonymous.com/Chorus/BOSS CE-1.jpg`
- `design/experimentalistsanonymous.com/Chorus/BOSS CE-2.pdf`
- `design/experimentalistsanonymous.com/Chorus/BOSS CE-300.jpg`
- `design/pedalpcb.com/cepheid`

### BOSS DC-2 Dimension Chorus

- `design/aionfx.com/blueshift
- `design/experimentalistsanonymous.com/Chorus/BOSS DC-2.jpg`

### EHX Small Clone Chorus

- `design/aionfx.com/lithium`
- `design/guitar-electronics.eu/small-clone-chorus-ENG.pdf`
- `design/guitarpcb.com/MM_Build_Instructions_New-2021.pdf`

### Walrus Audio Julia

- `design/pedalpcb.com/caesar-chorus`

## Compressor

### BOSS CS-3

- `design/experimentalistsanonymous.com/Compressors Gates and Limiters/Boss CS-3.gif`
- `design/experimentalistsanonymous.com/Compressors Gates and Limiters/Boss CS-3.jpg`

### B.Y.O.C. Optical Compressor

- `design/byoc/opticompinstructions.pdf`

### Convex Parallel Compressor

- `design/aionfx.com/convex`

### Dan Armstrong Orange Squeezer

- `design/byoc/mimosajrinstructions.pdf`
- `design/generalguitargadgets.com/osc`

### Diamond Compressor

- `design/aionfx.com/quartz`

### DOD 280A

- `design/generalguitargadgets.com/dod280a`
- `design/guitarpcb.com/BD_Squishy-Octopus.pdf`

### Flatline Compressor

- `design/aionfx.com/proxima`

### Ibanez CP10

- `design/generalguitargadgets.com/ibpcp10`

### Keeley Compressor

- `design/aionfx.com/aurora-deluxe`
- `design/pcbguitarmania.com/keepressor`

### MXR DynaComp

The Wikipedia article, [MXR Dyna
Comp](https://en.wikipedia.org/wiki/MXR_Dyna_Comp), introduces the classic MXR
Dyna Comp compressor pedal.

- `design/byoc/lilcompinstructions.pdf`
- `design/experimentalistsanonymous.com/Circuit Bending and Modifications/MXR Dynacomp.pdf`
- `design/experimentalistsanonymous.com/Compressors Gates and Limiters/MXR Dynacomp.gif`
- `design/generalguitargadgets.com/dnr_dc`
- `design/guitar-electronics.eu/Dyna-Comp-ENG.pdf`

### NostalgiTone Compressor

- `design/guitarpcb.com/2023-NostalgiTone-Singles-Compressor.pdf`

### Oceanid Optical Compressor

- `design/aionfx.com/oceanid`

### Ross/Dyna Comp

- `design/aionfx.com/aurora`
- `design/byoc/classiccompressorinstructions.pdf`
- `design/generalguitargadgets.com/dnr_ross`
- `design/guitarpcb.com/BD_MoRC.pdf`

## Delay

### BOSS DD-2 Digital Delay

- `design/experimentalistsanonymous.com/Delay Echo and Samplers/BOSS DD-2.png`

### BOSS DM-2 Analog Delay

- `design/aionfx.com/amethyst`
- `design/byoc/analogdelayinstructions.pdf`
- `design/byoc/classicdelayscheme.pdf`
- `design/experimentalistsanonymous.com/Delay Echo and Samplers/BOSS DM-2.jpg`

### B.Y.O.C. Classic Delay

- `design/byoc/classicdelayinstructions.pdf`
- `design/byoc/classicdelayscheme.pdf`

### B.Y.O.C. Echo

- `design/byoc/lilechoinstructions.pdf`

### D'lay Delay

- `design/guitarpcb.com/DLay-v3-2021.pdf`

### Ibanez Analog Delay

- `design/experimentalistsanonymous.com/Delay Echo and Samplers/Ibanez AD100.gif`
- `design/experimentalistsanonymous.com/Delay Echo and Samplers/Ibanez AD80.pdf`
- `design/experimentalistsanonymous.com/Delay Echo and Samplers/Ibanez AD9.pdf`
- `design/experimentalistsanonymous.com/Delay Echo and Samplers/Ibanez AD99.pdf`

### Ibanez EM-5 EchoMachine

- `design/aionfx.com/elysium`
- `design/experimentalistsanonymous.com/Delay Echo and Samplers/Ibanez EM5.png`

### Ibanez Soundtank DL5 Digital Delay

- `design/experimentalistsanonymous.com/Circuit Bending and Modifications/Ibanez DL5 mods.pdf`
- `design/experimentalistsanonymous.com/Delay Echo and Samplers/Ibanez DL5 Delay.gif`

### Mad Professor Deep Blue Delay

- `design/aionfx.com/vector`
- `design/effectpedalkits.com/echo-delay-kit-building-manual.pdf`
- `design/guitar-electronics.eu/Deep-Blue-Delay-ENG.pdf`
- `design/pedalpcb.com/seabeddelay`

### MXR Analog Delay

- `design/experimentalistsanonymous.com/Delay Echo and Samplers/MXR Analog Delay 1.png`
- `design/experimentalistsanonymous.com/Delay Echo and Samplers/MXR Analog Delay 2.png`
- `design/experimentalistsanonymous.com/Delay Echo and Samplers/MXR Analog Delay 3.png`

### PT-80 Digital Delay

- `design/generalguitargadgets.com/pt-80`
- `design/guitar-electronics.eu/delay-PT80-plus-ENG.pdf`

### SHecho

- `design/generalguitargadgets.com/ggg_shecho.pdf`

## EQ

### 6-Band Graphic EQ

- `design/generalguitargadgets.com/eq6bg`

### 10-Band Graphic EQ

- `design/experimentalistsanonymous.com/Tone Control and EQs/10 Band Graphic EQ.gif`

### BOSS GE-7 Graphic EQ

- `design/experimentalistsanonymous.com/Tone Control and EQs/BOSS GE-7.pdf`
- `design/guitar-electronics.eu/GE-7-graphic-equalizer-ENG.pdf`

### Ibanez Graphic EQ

- `design/experimentalistsanonymous.com/Tone Control and EQs/Ibanez Graphic EQ.gif`

## Fuzz

### 4-Track Fuzz

- `design/guitarpcb.com/4-Track-Fuzz-2022.pdf`

### 69 FUZZ SILICON

- `design/guitar-electronics/69-FUZZ-ENG.pdf`

### American Fuzz

- `design/gitarpcb.com/American-Fuzz-v5-2021.pdf`

### Amptweaker Tight Fuzz

- `design/aionfx.com/cinder`

### Astrotone Silicon Fuzz

- `design/aionfx.com/astra`

### Big Cheese

- `design/generalguitargadgets.com/geo_great_cheddar_v6.pdf`

### Blackout Musket Fuzz

- `design/aionfx.com/zelus`

### BOSS FZ-2/FZ-3

- `design/aionfx.com/argent`
- `design/experimentalistsanonymous.com/Fuzz and Fuzzy Noisemakers/BOSS FZ-2.jpg`

### B.Y.O.C. Lil Fuzz

- `design/byoc/lilfuzzinstructions.pdf`

### Colorsound Tone Bender

- `design/aionfx.com/zeta`

### ColorSound ToneBender (Mark II Professional)

- `design/generalguitargadgets.com/tb_m2p`

### ColorSound ToneBenders (3-knob)

- `design/generalguitargadgets.com/tb3`

### ColorSound Jumbo ToneBender

- `design/generalguitargadgets.com/tb_jumbo`

### ColorSound Supa Tone Bender

- `design/generalguitargadgets.com/tb_supa`
- `design/guitarpcb.com/CT-Supa-Fuzz-v4-2022.pdf`

### Cornish NG-3 Silicon Fuzz

- `design/aionfx.com/nysiad`

### Cornish P-1 Fuzz

- `design/aionfx.com/halo-deluxe`

### Dallas-Arbiter Fuzz Face

- `design/aionfx.com/epsilon`
- `design/aionfx.com/proteus`
- `design/aionfx.com/solaris`
- `design/generalguitargadgets.com/ff5`

### Dark Side of the Moon Fuzz

- `design/guitarpcb.com/DSOTM-v4-2021.pdf`

### Dunlop Fuzz Face

The Wikipedia article, [Fuzz Face](https://en.wikipedia.org/wiki/Fuzz_Face),
provides background material on the Fuzz Face.

The Fandom article, [Fuzz Face](https://wahwah.fandom.com/wiki/Fuzz_Face),
provides background material on the Fuzz Face.

- `design/guitar-electronics.eu/Fuzz-Face-ENG.pdf`

### EHX Big Muff Pi

Loick Jouaud, provides us with [The history of the big muff over
time](https://anasounds.com/big-muff-history/).

Kit Rae goes into great technical detail in his four-part article, [Big Muff Pi
Versions and
Schematics](https://www.bigmuffpage.com/Big_Muff_Pi_versions_schematics_part1.html).

- `design/aionfx.com/corvus`
- `design/aionfx.com/halo`
- `design/byoc/largebeavernycinstructions.pdf`
- `design/byoc/largebeaverrussianinstructions.pdf`
- `design/byoc/largebeavertriangleinstructions.pdf`
- `design/byoc/lilbeaverinstructions.pdf`
- `design/byoc/lilbeavernycinstructions.pdf`
- `design/byoc/lilbeaveropampinstructions.pdf`
- `design/byoc/lilbeaverramsinstructions.pdf`
- `design/byoc/lilbeaverrussianinstructions.pdf`
- `design/generalguitargadgets.com/bmp`
- `design/generalguitargadgets.com/opamp-bmp`
- `design/guitar-electronics.eu/Big-Muff-ENG.pdf`
- `design/guitarpcb.com/BD_BMP-OP-AMP-v2.pdf`
- `design/guitarpcb.com/BMP-OPAMP-v4-2021.pdf
- `design/guitarpcb.com/MUFFN-v4-2022.pdf`

### EHX Muff Fuzz

- `design/generalguitargadgets.com/muff`

### ETI Fuzztone

- `design/aionfx.com/atom`

### Fat Cat Fuzz

- `design/guitarpcb.com/Fat-Cat-Fuzz-BD.pdf`

### Foxtrot Fuzz

- `design/guitarpcb.com/Foxtrot-Fuzz-v1-2023.pdf`

### fOXX Tone Machine

- `design/aionfx.com/vulcan`
- `design/generalguitargadgets.com/ftm`

### Gretch Controfuzz

- `design/generalguitargadgets.com/ggg_controfuzz.pdf`

### NostalgiTone 60s Fuzz

- `design/guitarpcb.com/2023-NostalgiTone-Singles-Fuzz.pdf`

### NostalgiTone Gypsy Fuzz
 

- `design/guitarpcb.com/2023-NostalgiTone-Singles-Gypsy-Fuzz.pdf`

### NostalgiTone Harbinger Fuzz

- `design/guitarpcb.com/2023-NostalgiTone-Singles-Harbinger-Fuzz.pdf`

### Hornet

- `design/generalguitargadgets.com/hornet`

### Hot Silicon Tone Bender

- `design/aionfx.com/zircon`

### Hypercube Fuzz / Distortion

- `design/aionfx.com/hypercube`

### Industrial Fuzz

- `design/guitarpcb.com/IndFuzz_v6-2022.pdf`
- `design/guitarpcb.com/IndFuzz_v7.pdf`

### JHS Muffuletta

The JHS Muffuletta integrates six different variations of the Big Muff circuit
into a single effects pedal. The Blues Box should utilize a similar approach to
maximize the fuzz variations available to the Blues guitarist.

In his YouTube video, [EVERY Big Muff In This Pedal? JHS Pedals Muffuletta Fuzz
Pedal](https://www.youtube.com/watch?v=lK1BLH-KkT0), Josh Scott (JHS Pedals)
does a deep-dive on the circuits immortalized in the Muffuletta.

### Jordan Bosstone

- `design/generalguitargadgets.com/jbt`

### Lava Rim 2

- `design/generalguitargadgets.com/muff_lr`

### Maestro MFZ-1

- `design/byoc/lilblackkeyinstructions.pdf`
- `design/generalguitargadgets.com/fz1s`

### Mosrite Fuzzrite

- `design/aionfx.com/orpheus`
- `design/generalgadgets.com/secf_mrfr`

### NostalgiTone Luna Fuzz

- `design/guitarpcb.com/2023-NostalgiTone-Singles-Luna-Fuzz.pdf`

### One Knob Fuzz

- `design/guitarpcb.com/OKF-v2-2021-Build-Document.pdf`

### Rocket

- `design/generalgadgets.com/rocket`

### Shin Ei Companion Fuzz

- `design/generalgadgets.com/secf_sc`

### Sola Sound Tone Bender 

The Wikipedia article, [Tone
Bender](https://en.wikipedia.org/wiki/Tone_Bender), introduces the Tone Bender
Fuzz pedal.

### Tone Bender Mk. II Germanium Fuzz

- `design/aionfx.com/deimos`

### Tone Bender Mk. III Germanium Fuzz

- `design/aionfx.com/phobos`

### Torus Lo-Fi Fuzz / Mid-Fi Demo Tape Fuzz

- `design/aionfx.com/torus`

### Tycho* Octave

- `design/generalgadgets.com/toct`

### Univox Super Fuzz

- `design/aionfx.com/rift`
- `design/generalgadgets.com/superfuzz`

### Way Huge Swollen Pickle

- `design/pedalpcb.com/gerkin`

### ZVEX Fuzz Factory

- `design/aionfx.com/flare`
- `design/guitar-electronics.eu/FUZZ-FACTORY-ENG.pdf`

### ZVex Woolly Mammoth Fuzz

- `design/guitar-electronics.eu/Wolly-Mammoth-ENG.pdf`
- `design/pedalpcb.com/snuffy`

## Overdrive

### Prince of Tone

- `design/aionfx.com/achilles`
- `design/pedalpcb.com/pauper`

### King of Tone

The Fandom article, [King of
Tone](https://wahwah.fandom.com/wiki/King_of_Tone), /provides background
material on the King of Tone.

- `design/aionfx.com/theseus`
- `design/byoc/royalflushinstructions.pdf`
- `design/guitar-electronics.eu/King-Of-Tone-ENG.pdf`
- `design/pedalpcb.com/paragon`

### Boss BD-2 Blues Driver

For background material on the BOSS BD-2 Blues Driver, consult the Fandom
article, [BD-2 Blues Driver](https://wahwah.fandom.com/wiki/BD-2_Blues_Driver).

The Gear Page thread, [Boss Blues Driver Appreciation Society - All things BD
related. Waza, Clones, Mods, Keeley Pedals and DIY
Kits](https://www.thegearpage.net/board/index.php?threads/boss-blues-driver-appreciation-society-all-things-bd-related-waza-clones-mods-keeley-pedals-and-diy-kits.2497787/),
is a potpourri of useful Blues Driver-related material.

- `design/aionfx.com/sapphire`
- `design/byoc/blueoverdriveinstructions.pdf`
- `design/experimentalistsanonymous.com/Distortion Boost and Overdrive/BOSS BD-2.gif`
- `design/guitar-electronics.eu/Crunch-Box-ENG.pdf`
- `design/pedalpcb.com/cobalt`
- `design/musikding.de/bloozehound`

#### Modifications

Josh Scott (JHS Pedals) discusses how to modify the BOSS BD-2 Blues Driver in
his video, [How To Modify A BOSS Blues Drive BD-2 Overdrive
Pedal](https://www.youtube.com/watch?v=CtnKQT8TgIg).

There is a thread in the Pedal PCB forum: [BD-2
Mods](https://forum.pedalpcb.com/threads/bd-2-mods.6790/)

There is a thread in the Gear Page forum: [Boss BD-2 vs. Keeley BD-2] which
essentially argues that Robert Keeley's mods are preferred over the stock BD-2.

Chris Pearson,  outlines his Keeley-inspired mods to the BD-2 circuit in [DIY
Boss BD-2 Blues Driver "Keeley
Mod"](https://www.cpearson.me.uk/2021/12/20/diy-boss-bd-2-blues-driver-keeley-mod/)

This github site documents how to add the Keeley mod to the Pedal PCB Cobalt
kit: [colganr/Boss-BD2-Keeley-Mod-Documents: Supporting Documentation for
PedalPCB to Keeley BD-2
Mod](https://github.com/colganr/Boss-BD2-Keeley-Mod-Documents)

[Monte Allums Guitar & Pedal Mods](https://monteallums.com/wordpress/) includes
four different mod kits for the BBD-2.

### FulltoneFulldrive 2 MOSFET

- `design/guitar-electronics.eu/Fulldrive2mosfet-ENG.pdf`

### Ibanez Tube Screamer

The Wikipedia article, [Ibanez Tube
Screamer](https://en.wikipedia.org/wiki/Ibanez_Tube_Screamer), introduces the
classic tube screamer pedal.

#### Ibanez TS-808

- `design/aionfx.com/stratosphere`
- `design/byoc/classicoverdriveinstructions.pdf`
- `design/byoc/classicodschematic.pdf`
- `design/byoc/mododinstructions.pdf`
- `design/experimentalistsanonymous.com/Distortion Boost and Overdrive/Ibanez TS-808.jpg`
- `design/generalguitargadgets.com/its8`
- `design/guitar-electronics.eu/Tube-Screamer-ENG.pdf`
- `design/guitarpcb.com/Tube-Screaming-Preamp-2021.pdf`
- `design/guitarpcb.com/Tube-Screaming-Ultra-v4-2021-.pdf`
- `design/pedalpcb.com/lgsm`

#### Ibanez TSV808

- `design/aionfx.com/velorum`

#### Ibanez TS-9

- `design/aionfx.com/stratus`
- `design/experimentalistsanonymous.com/Distortion Boost and Overdrive/Ibanez TS9.gif`

#### Ibanez TS-10

- `design/experimentalistsanonymous.com/Distortion Boost and Overdrive/Ibanez TS-10.gif`

#### JHS Bonsai

Josh Scott (JHS Pedals) explains the JHS Bonsai in his video, [JHS Pedals
Bonsai: Nine Classic Tube Screamers in One
Box](https://www.youtube.com/watch?v=MZQlK0qUqek&t=23s).  He goes into detail
about the evolution of the "tube screamer" circuit over time.

The JHS Bonsai integrates nine different "tube screamer"-like circuits into a
single effects pedal. The Blues Box should use a similar approach to combine
the collective knowledge of the three different Ibanez circuits and the
well-established modifications to them.

#### Runoffgroove UBE Screamer

- `design/aionfx.com/ube-screamer`

### Klon Centaur

The Wikipedia article, [Klon
Centaur](https://en.wikipedia.org/wiki/Klon_Centaur), provides background on
the much-sought-after Klon Centaur pedal.

The Interstellar Audio Machines article, [The History of the Klon
Centaur](https://interstellaraudiomachines.com/blogs/news/the-history-of-the-klon-centaur?srsltid=AfmBOorYEGd_CvERq3heF_GOQyIDuWL5PcvJYL1O5AHDqxuk1Rrx1vUB),
provides useful background on the seemingly mythical Klon Centaur overdrive
pedal.

- `design/aionfx.com/refractor`
- `design/byoc/silverponyinstructions.pdf`
- `design/byoc/silverponyschematic.pdf`
- `design/byoc/silverpony2instructions.pdf`
- `design/generalguitargadgets.com/kc`
- `design/guitar-electronics.eu/klon-centaur-ENG.pdf`
- `design/guitarpcb.com/MKC-v4-2021-Build-Document.pdf`
- `design/pedalpcb.com/kliche`

### Marshall Bluesbreaker

For an introduction to the  history of the Marshall Bluesbreaker pedal, consult
the Pedaltown article, [The Story of the Marshall Blues Breaker
Pedal](https://pedaltown.nl/en/the-story-of-the-marshall-blues-breaker-pedal).

Josh Scott (JHS Pedals) does a deep-dive on the Marshall Bluesbreaker pedal in
his video, [What Is A Blues Breaker Guitar
Pedal?](https://www.youtube.com/watch?v=s54Vrx9rTHY).

- `design/aionfx.com/cerulean`
- `design/byoc/bbodinstructions.pdf`
- `design/byoc/britishbluesschematic.pdf`
- `design/byoc/lilbreakerinstructions.pdf`
- `design/generalguitargadgets.com/mbb`
- `design/guitar-electronics.eu/BB-Preamp-ENG.pdf`
- `design/guitarpcb.com/Blues-Buster-v2-2022.pdf`
- `design/pedalpcb.com/bluebreaker`

### Nobels ODR-1 Natural Overdrive

- `design/aionfx.com/andromeda`
- `design/aionfx.com/andromeda-deluxe`
- `design/experimentalistsanonymous.com/Distortion Boost and Overdrive/Nobels ODR-1 Plus.pdf`
- `design/experimentalistsanonymous.com/Distortion Boost and Overdrive/Nobels ODR-1.pdf`
- `design/pedalpcb.com/nobleman`

## Reverb

### Accutronics Reverb

- `design/guitar-electronics.eu/reverb-ENG.pdf`

### ADD-VERB

- `design/guitarpcb.com/ADD-VERB-v1.5-2021.pdf`

### BOSS RV-3

- `design/experimentalistsanonymous.com/Reverb/BOSS RV-3.jpg`

### B.Y.O.C. Lil Reverb

- `design/byoc/lilreverbinstructions1_0.pdf`

### Digital Reverb

- `design/generalguitargadgets.com/d-verb`

### Earthquaker Devices Ghost Echo

- `design/pedalpcb.com/spiritbox`

### Sproing Reverb

- `design/pedalpcb.com/sproing`

### Stage Center Reverb

- `design/generalguitargadgets.com/sc_verb`

## Rotary

### Weslie Modulator

- `design/generalguitargadgets.com/weslie`


## Tremolo

### Apollo Tremolo

- `design/guitarpcb.com/BD_Apollo-Tremolo.pdf`

### BOSS TR-2

- `design/experimentalistsanonymous.com/Tremolos and Panners/Boss TR-2.pdf`

### Brown Face Harmonic Tremolo

- `design/byoc/brownfacetremoloinstructions.pdf`

### Craig Anderton Tremolo

- `design/generalguitargadgets.com/catrem`

### EA Tremolo

- `design/byoc/treminstructions.pdf`
- `design/byoc/tremolitoinstructions.pdf`
- `design/generalguitargadgets.com/eat`
- `design/guitarpcb.com/EA-Tremolo-v4-2021.pdf`

### NostalgiTone 60s Tremolo

- `design/guitarpcb.com/2023-NostalgiTone-Singles-Tremolo.pdf`

### Tremulus Lune

- `design/aionfx.com/luna`
- `design/guitarpcb.com/apollo-tremolo`

### VibroBot Tremolo

- `design/pedalpcb.com/vibrobot`

## Tuner

- `design/pedalpcb.com/tuner`

## Uni-Vibe

### ElectroVibe

- `design/pedalpcb.com/electrovibe`

### NostalgiTone Vibe

- `design/guitarpcb.com/2024-NostalgiTone-Singles-Vibe.pdf`

### Runoffgroove Tri-Vibe Vibrato/Phaser

The project page for this pedal is located
[here](https://www.runoffgroove.com/tri-vibe.html).

- `design/aionfx.com/tri-vibe`
- `design/musikding.de/tri-vibe`

### Univox Univibe

- `design/aionfx.com/straylight`
- `design/generalguitargadgets.com/univox-univibe`
- `design/guitar-electronics.eu/univibe-ENG.pdf`
- `design/guitarpcb.com/The-Vibe-v4-2021.pdf

## Wah-Wah

### B.Y.O.C. Drop-in Wah

- `design/byoc/wahinstructions.pdf`

### Dunlop Cry Baby Wah

- `design/experimentalistsanonymous.com/Filters Wahs and VCFs/Dunlop Crybaby 95.gif`
- `design/experimentalistsanonymous.com/Filters Wahs and VCFs/Dunlop Crybaby.pdf`
- `design/experimentalistsanonymous.com/Filters Wahs and VCFs/Dunlop Original Crybaby.gif`

### Inductor Wah

- `design/generalguitargadgets.com/wah`

### MoWah

- `design/guitarpcb.com/BD_MoWah-Advanced-Mod-Guide.pdf`
- `design/guitarpcb.com/BD_MoWah.pdf`

### VOX V847A

- `design/experimentalistsanonymous.com/Filters Wahs and VCFs/Vox Wah V847.gif`
- `design/generalguitargadgets.com/vox-847`

# Utility Circuits

## 3PDT Buffer Board

- `design/guitarpcb.com/Buffer-Board-v3-2021.pdf`
- `design/guitarpcb.com/BD_Silent-Tuning-Buffer.pdf`

## A/B Switch Box

- `design/generalguitargadgets.com/sw_ab`

## A/B/Y Switch Box

- `design/generalguitargadgets.com/sw_aby`

## Single Effects Loop Switch Box

- `design/generalguitargadgets.com/sw_loop`

## Dual Effects Loop Switch Boxes

- `design/generalguitargadgets.com/sw_loop2`

### Easy Order Switcher

- `design/guitarpcb.com/BD_Easy-Order-Switching-Board-3PDT-Toggle.pdf`
- `design/guitarpcb.com/BD_Easy-Order-Switching-Board-4PDT-Footswitch.pdf`

## Effects Order Switcher

- `design/generalguitargadgets.com/sw_ordertl`

## TransLocator

- `design/generalguitargadgets.com/sw_tloc`

# Credits

Many companies and individuals have contributed to the collective knowledge of
guitar effects. It would vbe the height of arrogance and ingratitude to ignore
their contrabutions, or fail to give them proper credit for their work.
Whether they participated in the original designs, modified existing designs,
experimented with new circuits, were involved in tracing circuit designs, or
worked on new circuit layouts, all participated in the grand work of preserving
guitar effects.  Moreover, failing to give them proper credit or feigning
authorship for someone else's work is plagiarism. It is both unethical and
unacceptable.

The Blues Box project will properly document all known contributions of others'
work.
