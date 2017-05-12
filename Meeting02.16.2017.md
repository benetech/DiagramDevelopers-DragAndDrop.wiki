# D&D Meeting 2/16/17

## Participants: Charles LaPierre, Jesse Greenberg, Jason White

## Regrets: Sina Bahram, Bruce Walker, James Gable, Jason Schwab

## Discussion:

Jason: We need to define a taxonomy for different Drag and Drop operations and map them to the Macmillan and Phet simulations.

Jason: How to link these to accessible strategies.
Destinations on how to solve the problems.

Charles: What about why the ARIA drag/drop gestures deprecated.

Jason: There were various concerns about those attributes, they didn’t solve a problem that you couldn’t solve with a simple select operations.  Two object selection problem, and if it went beyond that then the attributes didn’t really help.  There were other concerns as well.  It tells you if the object is being grabbed and it helps you with what with happen when you drop it.

Jason: f there is no path from source to destination is not significant then its just a simple select and drop.

Jason: James Craig wanted real examples that were really used.


Jason: Wayne Dick has some work on ordering of objects.  How can you reduce cognitive load, maybe reduce the # of swap operations to get the correct order.

Jason: IDRC has some very good examples on our D&D list of order problems and the one where the regular up/down for focus/control modifier move object around in the list seems to work fairly well.

Charles: you could use up/down and right/left arrows could be interesting if we can match to a Grid.

Jesse: I remember registering listeners to key events so SR users could move around in 2D.

Jason: CTRL key held down with other keys  There is also something where you could enter the # for ordering. Home/End Page/Up/Down for jumping in addition to arrow up/down.

Jason and Charles: work initially on the EPUB MathML with Mark Hakkinen’s CSS hiding approach.

Charles: ROLE.  Image and MathML.

Natural Language: Eric and Carlos will bring it brings text based web interaction, eventually speech in/out.  There is a group working on that at ETS.  Want to see how people interact with the textual version.  

Parallel DOM: Jesse - accessible simulations : challenge for a11y all interactivdes are visual.  SVG and transforms and AT can’t understand it.  TO get around this a 2nd HTML doc ontop visually hidden. and provide additional content and thought the A11y APIS.  how to render that on the fly to have 1 encapsulated with both DOMS is the trick.

Jason: are you using CSS to hide it?

Jesse: CSS invisible. challenges, mobile VO tries to highlight that.  Maybe shadow DOM 

Jason: sounds good reading today it seems the implementations are proceeding webkit, blink Gekko on all web specifications including Shadow DOM.

Jason: Using shadow dom could be a very effective way to do this inside the SVG.

Jason: SVG in the W3C, is still operating, I think the charter is for review.  The SVG a11y TF is still active, and ATA WG TF is still working and maybe now the ARIA WG. 

Charles: UI/UX from Benetech / Macmillan that will be available during the code sprint.

Jason: how to set up matching problems and create an association between different objects.  and we don’t have the right a11y solution yet.  Jennifer Grant showed something last week its not perfect but getting close.

Jason: I will bring my computer from work windows 10 with Emac, ssh, git etc…

Jason: Orientation Information Tool (might have some form of that available)  

Jesse: is this only to be used for AT?  

Jason: it could be useful for a variety, including ARIA regions etc.  Simple prototype.  Working with a few basic examples.  Need to talk to Mark to bring that in.

Charles: See you all the Code Sprint!