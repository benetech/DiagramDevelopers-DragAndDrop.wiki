# Drag and Drop 11/01/19

## Present: 
Charles, Jason, Richard, KP, Bruce, Jesse, Sina

## Audio Recording
Here is a [link to the audio recording](https://benetech.zoom.us/recording/share/qwP_q4QMBNSrMWZlYm2Gotf2AxxU4z6Eswt5lau51viwIumekTziMw) and text transcript.

## Discussion

[Accessible Drag and Drop Analysis, Classifications and Examples](https://benetech.github.io/DiagramDevelopers-DragAndDrop/Drag_and_Drop_Accessibility.html) Document


Jason: Need to get this document to the point where we can publish this.  Need to set some kind of schedule.  I can still devote some time to make changes to if necessary, so we can send this out to the wider community.  Use Github to drive this to finalize this document.

KP: Week 3 at Benetech, new VP of Labs. Coming up to speed on all our projects at Benetech.  30 years in Tech, Longest at Sun Microsystems, now part of oracle.

Charles: Added WeScheme example link from Sina into the table, and Last modified.

Sina: where did we land on Phet Examples?

Jason: example of the Fluid example (sortable list) I had it working but a few others couldn't get it to work.  Maybe an extension, and we didn't include it in our document for that reason.  There was another example I just circulated to the mailing list, list sorting example and a fairly elegant (simple category) Paul's example.  I think it is new.

Sina: playing with it now.

Richard: Blocks for All example needed. I will send you the example.

Sina: lets just make sure all iOS items together etc.

Jason: can we editorially address that, propose: all review the text and the table and set a period of time, any issues go to GitHub and address and close the issues.  and have a brief meeting to circulate and promote this.

Charles: what about a webinar?

Jason: That is a rather good idea.

Charles: reasonable time frame?

Jason: away next week w3c XR workshop.  

Charles: How does a month for review and file Github issues.

Sina: sounds reasonable.

Sina: Lets reduce noise and have folks add to the Watch Github

Sina: Not a generalized D&D, it works for finite lists for that example you circulated.  Its very well done, speech mappings done right, it is important, finite lists (named locations for slots) it wouldn't scale well, and this is not a criticism.  You wouldn't want to do this with a large # of items.  (Keypresses in the list view better for sorting inline for large lists)

Jason: small research project ETS is looking at these sorting tasks.  results maybe late next year, but if the developers working group could site this.

Charles: we can always add any links to documents that get published after our award ends.

Jason: That research will be interesting, look at underlying strategies, and cognitive processes involved.  Will send information once available.

So we are going for Dec 2 with a meeting after.

Jesse: Accessibility Matrix: contents of these matrix, there are a couple entries that we don't have a solution for.

Jason: I don't think we are making a claim about that.  

Jesse: these are all of the D&D interactions we can think of and these are the solutions.  Some of them have solutions some haven't.

Sina: before publishing: 1st phase survey of all enumeration ranking and sorting.  2nd phase may benefit from accessibility focus / ranking, what is considered easy/intermediate/advance a11y implementation are. 

Jason: purpose to illustrate the different cases, without qualitative statements on the accessibility.

Richard: focused on SR/Blind users (what about switch and other mechanisms.  The text is soposto cover that.
Blocks for All is switch accessible as well.  Which column?

Jason: we can add a state of Accessibility column.  switch related issues we can elaborate that as well in this column.  

Richard: eye gaze, and maybe other input devices , someone uses some special device like mouse keys etc.

Charles: even Speech input

Sina: we did talk about this and it was based on who can help put these into the table.  We are saying it is switch compatible or that it has been designed for switch so that it has a pleasant experience.

Jason: if we want to have a categorization of level of accessibility and easy of use.

Richard: if you have 100 items on the screen it might be arduous to access with a switch vs. hierarchy design. 

Sina: we need to set expectation 

Jason: Accessibility and Usability

Richard: What about getting feedback with a repopulated subject 

Sina: yes we can specify the subject 

Sina: intent of this work and how people will use it.  I this was meant to be informative.

Jason: further refinement this is not guidelines.

Jesse: Yes I agree, if it generated comments thats better.

Charles: we could write something into a future award, producing guidance on usability for Drag and Drop interactions.

Jason: Note to Charles to a future deliverable, I would like to be included in helping define.

Richard: Betsy DeVoss, is pretty demoralized currently as the state of accessibility money for education.
Want to keep the research of all the PhET, WeScheme, BlocksForAll should be written into the grant.

Jason: multimodal interfaces, virtual/augmented reality will find their way into education, and suggest they will get into education and use that to promote the research.
We need to review what we have, and clarity of switch input and any other inputs if we need to describe better, and editorial and add the implementation notes.  Anything else to add.

Jesse: there is input modality, (touch keyboard, )
Jason: we can add switch there with a note on if its optimized.
same something about the quality of the implementation.

Charles: Notes field not enough?

Richard; Keyboard means no mouse?

Sina: no, just keyboard (keyboard without a mouse). Keyboard Only.Keyboard-only should be added

Jason: we can add some notes./ legend. 

Richard: speech/keyboard-only, keyboard & mouse, switch/ touch, mouse

Sina: switch emulates keyboard but thats not 100% true that switch implements keyboard, so we need to technical accessibility vs. comfort 1/2/3/ comfort for switch user (not satisfaction) level of effort. LOE affordance, could get at a comfort ratio.

Speech input, keyboard, mouse, touch, (where other things can be mapped to on of those)
Speech gets mapped to keyboard or mouse to be pedantic.  
only if it natively understands it.

Jason: specific support or optimization for that modality.

Sina: everything is coded for mouse, then they add keyboard support and then that helps switch / speech, does everything has grouping mechanism for switch users etc. 

Richard: paragraph in the explanation of what this table is about and what it includes.

Charles: I will create the issue, then folks can respond.

Sina: gaze tracking maps to mouse.  touch is getting there as a first class citizen 

Jason: req. WCAG 2.0 keyboard access observation that many other methods will emulate keyboard. which is why it was agreed on.

Action: Charles to create GitHub issue on adding a paragraph on input modalities.
Notes or notes input field if an implementation has been optimized, we can add it to the notes field.
Everyone to review by dec 2
Add mechanism to add comments.








