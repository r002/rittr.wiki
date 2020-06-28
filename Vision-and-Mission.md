Jeff Bezos famously commands all of his people to write _**"one-page user stories"**_ of any product they propose before doing anything. 

Here is my "user-story" for Rittr:

# **Project Codename: Rittr** (to be renamed later)
## _**Mission:  Reimagine a future legal framework for humanity that leverages technology to better connect dictators and subjects with minimal middle-people.**_

![](https://user-images.githubusercontent.com/45280066/85957491-c5ce1000-b95b-11ea-8121-558ed36659a7.png)

_Partially inspired by:  [Community S3E02 - "Geography of Global Conflict"](https://community-sitcom.fandom.com/wiki/Geography_of_Global_Conflict)_

## Introduction:
Partially inspired by America's positively calamitous response to COVID-19 this year, I've decided to reimagine a universe where democracy as a mode of government has been _**banished**_ and instead replaced with a new world order of fascist, authoritarian rule.

In my make-believe universe, I imagine sovereign entities ("nation-states") to be ruled by single (hopefully benevolent) dictators.  There is no "democracy", "republic", or "congress" in my fantasy universe.  Here, the concept of "voting" doesn't even exist.  Instead, a nation-state's dictator simply promulgates from on high any random thought s/he may have for the day via my app.  All of the subjects of his/her land then receive a new Edict on their smartphone.  (All subjects are issued smartphones from birth.)  Each Edict has two parts:  _Law_ and _Punishment_.  Here is an example of an Edict that would be broadcast:

> _Attention, all subjects of Robertland.  On this date of Sunday, June 28th, 2020, your BDFL, King Robert, has promulgated:_ \
> _**Law:**_  _Thou shall not cut toast diagonally on Sundays._ \
> _**Punishment:**_  _Public flogging of a thousand lashes in the town square._

## Feature Summary:
1. Subjects of a nation state are subscribed from birth to their BDFL's EventStream of Edicts (haha, `"EdictStream"`).
2. If the Subject happens to be a dual-citizen of two different countries, s/he is subscribed to both nation's EdictStreams.  Depending on the subject's geo-location, s/he will be subject to whatever laws of the land inside whatever geo-fenced area s/he is in.  (Not sure how jurisdiction/jurisprudence works in international waters or in space yet.  Figure out later.)
> (Share the "Red Fort" story one day which inspired this geo-fencing idea.  But essentially-- when you're a guest in someone else's country, you need to follow their rules.)
3. Subjects are the peons/peasants/plebeians/serfs of this world.  Due entirely to luck, they will never rise to any position of wealth, power, or influence.  They are destined to simply receive edicts on some random basis from their BDFL and are then expected to follow them or be punished.
4. Only BDFLs can _**promulgate**_ (basically, "tweet") Edicts.
5. BDFLs can _**"Submit an Application of Subservience"**_ to another BDFL (similar to Twitter's idea of "following" but with a twist).  _In Version 1, Subservience Applications are always automatically accepted._  Once a "beta" BDFL submits to another "alpha" BDFL's rule, all of the "beta" BDFL's subjects will also be subscribed to the "alpha" BDFL's EdictStream.  At this point, "beta" subjects will receive a unified "EdictStream" of both "alpha" and "beta" edicts.
6. At any time, a beta BDFL can _**"declare independence"**_ from an alpha BDFL ("unfollow").  When this renouncement happens, all beta subjects are likewise unsubscribed from the alpha EdictStream.  _In Version 1, all Declarations of Independence are always automatically accepted._

## The "Jurisigraph" or "J-Graph":
Since a picture is worth a bajillion words, here is a visualization of the Jurisdiction-Graph, ie. **"Jurisigraph"** or **"J-Graph"**-- the J-Graph shows the state of jurisdiction in my universe at any given point in time.  (Ie. Who is being ruled by whom and the hierarchy of jurisdiction-- ie. what laws you (a subject) are subject to.)

![](https://user-images.githubusercontent.com/45280066/85957510-eb5b1980-b95b-11ea-8fe8-6c172ca039f6.png)

## Future ideas/questions:
1. Are subjects allowed to renounce their prime BDFL?  Ie. [Pull an Eduardo Saverin?](https://www.forbes.com/sites/briansolomon/2012/05/11/eduardo-saverin-renounces-u-s-citizenship-ahead-of-mega-facebook-ipo/#3fc6fd371ff6) (Prime BDFLs are the first BDFL a subject is subscribed to.  Hmm… does a child inherit his mom or dad's BDFL, if different?  Or is polygamy allowed in this universe?  Another edge case ("child with multiple parents") to contemplate later.) 
2. Are subjects allowed to directly submit to other BDFLs?
> My thinking is "no" at the moment.  If I do ever attempt to implement this feature one day, the "Truth Compatibility Engine" (Future Idea #3) is going to be super-important to figure out.
3. Eventually, "laws and proclamations" can be reduced to mathematical truth statements.  Only allow nations with compatible systems of law to submit/accept each other.  An example:
> _Bobville has promulgated a law:  "Every Sunday you must eat a Cheeseburger."_ \
> _Alicetown has promulgated a law:  "We are all vegetarians.  Eating beef is illegal."_
>
> In this example Bobville's submission of subservience to Alicetown would be rejected.  (The assumption here being all cheeseburgers in this universe are beef and Beyond Meat/Impossible Burgers don't exist.)
4. Man, should I rename _"Submit Application of Subservience"_ to _"Declare Allegiance?"_  _"Declare Allegiance"_ is semantically similar but doesn't connote (to the same degree, I feel) the _**hierarchical nature of submissions**_.  OTHO, I can totally see  this naming convention blowing up in my face one day and outraging certain people in the future.  Ugh.  Choices, choices…
5. Along that same vein:  Replace the title, "Dictator" with "Supreme Ruler" or "Supreme Leader"?
Disallow cyclical submission?  Eg.  If Bob has successfully submitted to Alice, Alice may not submit to Bob?