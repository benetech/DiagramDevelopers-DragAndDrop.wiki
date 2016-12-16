# Drag & Drop 10/28/16
## Attendees:
Elisabeth Barker

Rob Howard

Jason White

Charles LaPierre

Amaya Webster

Wayne Dick

Sina Bahram

Volker Sorge

## Executive Summary:

The inaugural meeting of the Drag and Drop sub-committee provided an opportunity to think analytically and strategically about how to make this common type of user interface interaction more accessible to people with disabilities. It was recognized that different approaches to accessibility should be recommended depending on the nature and purpose of the drag and drop interaction. Much of the meeting was devoted to exploring the salient differences between the various uses of drag and drop, and to identifying further work.

### Action Items:
* Rob Howard will look into the drag and drop uses of gaming
* Wayne Dick and Sina Bahram will meet offline to discuss cognitive offloading and sorting
* Charles LaPierre will schedule the Developers Working Group meeting and then schedule the Drag and Drop meeting for earlier

## Meeting Minutes:
Jason: The first item of business is to determine the objectives of the group. We will start by discussing the ideas the group has around use-cases, the underlying purposes and meanings of the interactions as well as a range of applications. 

Charles: I’ll start with something that came up last week with our survey for the DIAGRAM Center on technologies we should be looking at [for the DIAGRAM report]. We had a list of more than a dozen items and it is a cognitive load to rate these from one to fifteen or what have you, and that would be probably a good use case, where you grab one of the objects, one of the ideas and say yeah that’s the first one, put that into the bucket, grab the next one and move that to bucket number two, and then do that for all the rest of them in order. Moving them from one place and put them into another.

Jason: To elaborate on that, I had a look at that yesterday and if I remember correctly it’s a sixteen column table with radio buttons, so you have a matrix of possibilities of ranking these items from one to fifteen and you have to check the radio buttons in the appropriate rows and columns. I found it difficult to keep track of what my selections were a I was working through the problem. 

Charles: IMS global initiative work working on xml based standard for assessments.  Order ranking, and this could be implemented as a drag & drop.

Sina: are there d&D which do not fall in to one of two categories? The two categories being
1. source and the destination matter and drag and drop is one way of moving things from source to destination and vice versa
2. source and destination matter, but so does the journey 
for example: drag from area1, to area2 and as you’re doing so you might be highlighting things or have hover actions occur along the way

Jason: They are mutually exclusive.  There are different grades to which the journey matters.  That some highlighting happens but that wouldn’t be performing a keyboard interactions, but it still matters for visual presentation/cognitive but not the underlying semantics.  It’s a fine distinction between the two.

Sina: they may not be mutually exclusive but one is a superset.  Are there use cases which don’t fall into either those camps?

Volker: I’m wondering to the extent that the first case is necessary. When you have to pay attention to the dragging you can’t simulate that. For example if you need to drag something through a labyrinth where you are allowed to touch some things but not others, how you drag it, where you drag it, the line you drag it on, that’s less easy to simulate. I would argue that the first use case isn’t really a case.

Sina: I don’t disagree once we get to the implementation portion, but it is a situation presented to a user. I would go so far as to say it is possible to reduce the second group into alternative approaches. For example if all that matters in the journey is the overlap that would have occurred, then simply a collision list might be sufficient to reduce that one into a functional case.

Wayne: Is it necessary to have a visual representation or can it be represented by words? I think that is in a certain sense more to the point of accessibility. Is it necessary to have a drag and drop or can it be represented as a list mapping using other operations? Or is it the fact that we have a geometric distribution across the screen?

Sina: To respond to that, I think it’s actually a similar question to the one we are discussing. Are we restricting ourselves for the user? There are a lot of drag and drop operations with real time effect. Like complicated forms of sliders in which you are not actuating an individual slider, but something is sliding along a continuum. But there are other passive types of activities like sorting a list that may not be prompted by a question so much as a personal organization task. It’s a great point that you brought up of divinizing the scope. To speak to your partition, words vs. geometry is at the core of it. Whether or not a drag and drop operation is required is something we need to discover and then to have a solution, that is how the interaction is phrased, are we being tasked with recommendations there in and is the class of those recommendations going to be mapped to another interaction? I think it’s important to figure it out. 

Wayne: Is it necessary to have a visual representation or can it be represented by words? I think that is in a certain sense more to the point of accessibility. Is it necessary to have a drag and drop or can it be represented as a list mapping using other operations? Or is it the fact that we have a geometric distribution across the screen?

Sina: to respond to that, I think it’s actually a similar question to the one we are discussing. There was something at the end of that that struck me. You mentioned the question. I don’t think we are restricting ourselves to questions. There are a lot of drag and drop operations with real time effect. Like complicated form of sliders in which you are not actuating an individual slider, but something is sliding along a continuum. But there are other passive types of activities like sorting a list that may not be prompted by a questions so much as a personal organization task. It’s a great point that you brought up of divinizing the scope. To speak to your partition, words vs. geometry is at the core of it. Whether or not a drag and drop operation is required is something we need to discover that is how the interaction is phrased. Are we being tasked with recommendations there in and is the class of those recommendations going to be mapped to another interaction? I think it’s important to figure it out. A lot of scope questions on my end.

Wayne: some of these have really finite language that are easy to map and some don’t. Thank you for clarifying.

Jason: operation d&D movement to position something.  journey doesn’t matter no effects take place from source to sink but so many target locations to choose from and spatial location where destination is to other objects. And raises the distinction seems to be a case with the journey but never the less but difficult spatial is difficult.

Sina: may I suggest a second branch? We’ve been asking one, does the journey matter, two is the addressing scheme relative or absolute?  Third is in the number of possible journeys or destinations occupied finite or not?

Jason: It might be a case where it’s supposed to map to a real number.

Sina: both arbitrary but grounded in a little research, how about more than seven.

Wayne: In databases we have domains that are considered finite and infinite. A continuous curve across a screen is trying to represent the infinite. 

Rob: I might have a need for some clarifying points. For one I’m coming from this from an education perspective. So just to clarify that we are looking beyond that. I am all over the idea form moving from source to destination. I’m trying to identify with a case outside of a game where the journey matters.

Charles: Like dragging a balloon through hair and attaching it to a brick wall where one is charged with static electricity and sticks

Rob: So are we thinking if a sighted mouse user can do this and we’re trying to make it so a non-sighted or visually impaired user can do it.

Sina: if the mouse is able to be used that great, but keyboard/switch/speech interaction clear semantic regions and broken down.  How fast you move past the hair/brick or simply pass over it.

Wayne: a lot of us have been thinking in terms of multiple choice questions, so thanks for the balloon example. 

Jason: I think we have some useful distinctions here, so the question now is do we think these are getting to the right distinctions when we analyze the strategies we think should be employed to make the interactions more accessible. Are we drawing the distinctions in the right way? Looking around for comments on this before we start talking about how we might define the accessibility requirements.

Volker: Does it matter if we have a distinction in terms of the path that you need. Thinking linear verses three dimensional path. That could be a distinction on the complexity of drag operation. 

Jason: that seems to be journey matters and the path has complexity. So sort of a sub set. 

Charles: I’m assuming we don’t want to go into the realm of 3D and virtual reality. Let’ scope it at things that can be done on the web for right now. 

Wayne: One thing I like to make sure we note is that we need to ask first if there is a direct mapping to language. The sort of drops out the necessity of the graphical interface all together. I know in the instructional range it’s a nice enhancement for people who can’t see or can’t use their hands, so I think we should look at it should be dropped to language.

Charles: so would you say grab the balloon and pass it over the cat hair furiously then move it to the wall and see if it sticks?

Wayne: something like that, and then you’d have to ask yourself if that would be the same thing as dragging it. Are we really accessing the same skill? So that’s what I mean by can it be directly matched, would the language ultimately capture the experience [of the drag and drop]?

Sina: I see it as an alternative one. I’m trying to do a hard evaluation, which is to say let’s assume it’s a use case where it can be mapped to language and it can be made accessible manor. So what is the usefulness or the metric that you’re using to evaluate the benefit of mapping it to language. So not looking at is it possible, but can you help me understand what the benefit becomes?

Wayne: A lot of people with visual impairment navigate the world through sound and language so basically if it can’t be for an awful lot of people in that group it isn’t a possibility. So you would ask the question can I do this mapping, and then you might want to ask if I do this mapping am I giving the person an experience that is at all equivalent? If you can’t reduce it to language then it’s not there for them. 

Sina: It’s an interesting distinction because I’m trying to bring it back to the equivalent statement you made earlier. If the concept of geometry is where the disconnect lies then it seems a lofty transformation.

Wayne: if it’s a lofty transformation then we say that interface won’t work for this audience and if it’s important process to do, we can think of an alternative way to represent it. So that’s what I mean. We do an evaluation and we say this just really drops out the essence of what we were trying to do. I think in a lot of cases it will be obvious, thought we would want to run it past people who need a language interface. 

Jason: I think that’s getting into an interesting an appropriate distinction. If it’s difficult to express in words then it seems to me that the graphical information is essential in a way which it isn’t otherwise, so simply substituting linguistic interface with it in which the geometric aspect of the situation drop out isn’t providing an equivalent experience or at least an equivalent operation for the user to perform, so it does seem to be an appropriate way of analyzing it. I think some of the other distinctions we’ve discussed so far are also interesting. What isn’t clear to me is how you analyze the kind of drag and drop operation within the categories. 

Sina: is the question you asked about evaluating the successfulness or not of the accessibility of the proposed solution?

Jason: It was really about saying if we establish what the relevant criteria are that determine or that suggest an appropriate solutions so we can say for this category of cases we think these are the kinds of solutions that should be applied then I think we have a use for and effective analysis, and if we can do that in principal rather than in an ad hoc way then that is better and we are starting to reach for that in this discussion.

Sina: Can I get an example of a situation involving drag and drop that can’t be mapped to linguistics at some level?

Jason: I think that’s a good question. Another point I was going to introduce is if it can be described in language isn’t the right distinction in my view, because you can describe location and the surrounding and the entities occurring in that space in terms of the coordinates, but it might be too hard to solve a problem if it’s reduced to our converted to language. It seems to me to be a questions of if the linguistics characterization of the operation needs to be performed is cognitively accessible and if it is then that means we can easily represent it that way, but if it isn’t than it’s a harder case. And maybe it isn’t a sharp thing, maybe there’s a continuum.
Wayne: you encounter a graph that passes through a line at a fraction point, a straight line that’s passing through this point. With my eyes, if I was given a list of guesses about where it passes through the point, I’d give a poor guess, but if someone gave me an equation of that line and that point I could tell you exactly where it was, because I can’t see the relationships but I understand the analytical geometry underneath it. When we think of mapping it’s could you have this object goes to that object and there is still meaning.

Sina: I did not hear a drag and drop example in there. 

Wayne: No, you didn’t, I couldn’t think of one off the top of my head

Sina: the other aspect of it is that it’s important to distinguish between tasks that are in the non –educational setting and those that are being performed with instruction or impetrative that they be performed in a certain way. In the first example I think it’s out of scope because it becomes a transformation problem of alternate formats. We’re trying to solve the accessibility of interactions whether or not they are the best interaction.

Wayne: I understand that. It’s why I’m asking if there is a direct mapping. You can look for the subtle ones, but is there something really obvious and direct? For example when we are in the assessment realm and you’re dragging form list one to list two there is a finite way to do that that doesn’t involve dragging.

Sina: linguistics in a disruptive way is rather fantastic. For sighted users it can act as cognitive offloading. By moving one thing from one list to another you’re seeing what you’re building as you do it. Cognitive offloading might be a distinction we should keep in mind, does the form of the destination matters?

Jason: Just returning to a point that was made, I think it is a good idea with the scope of the work to focus on the cases where the nature of the operation, the direct manipulation aspect is so significant it isn’t readily substitutable by an alternative interface. The other interesting problem is the question of if you describe, if that’s true or not in a particular application context. If it isn’t you, then need to decide which alternative or range of alternatives of interfaces to offer depending on the underlying purpose of the operations. So do we want to solve both of those, or do we want to try and delimitate the really essential drag and drop operations and work on accessibility strategies to those?

Sina: we could, if we choose not to concentrate on the distinction criteria, we could choose an easy distinction criteria such as anything past pure source to destination. So that which cannot be mapped straight into a menu operation. 

Jason: I think we will make good conceptual progress along those lines given the discussion we’ve had so far. So we’re in the place where the journey matters but there is a finite set of journeys or destinations. I think we have a category of interfaces to think about where the solutions need to be elaborated on and we have distinctions we need to fine tune a bit and think more carefully on the kinds of examples that challenge our way of categorizing.  Okay, so now we need to start deciding what we are going to do about this. I think the immediate objective is to start planning what our next steps will be, so does anyone see some actions they would like to take?

Rob: I was thinking accessible game groups and looking at accessible gaming and seeing how they address certain problems. It seems it would fall into the second category where the journey matters. I can dig into the gaming environment and see if there are any examples.

Sina: take a look at relaxing the constraints to the following, which is whatever mechanism is appropriate to the theme is moving something for you. You’re not doing the dragging but you might be the one controlling the dropping. There might be some insights that accessible gaming has come up with for those operations. The one that comes to mind is where the game is moving something for you, like Frogger, or Tetris, you’re not dragging the piece, but where you are placing it has a significant impact on the state of the operation. 

Charles: and what about in a first person shooting game where you’re picking up objects in your backpack and move them around and move those objects in space. 

Sina: text adventure games might be another place to start. Linguistics games have solved those problems (Zork, inventory lists, bags, drop use on another item, etc.).

Wayne: I would like to look at sorting and order operations. It’s one that has an obvious reduction to language, but the drag and drop compared to pair by pair is a real cognitive off-loading problem.
Sina: If you want to take the lead on that, I’m happy to discuss with you online. 

Wayne: I’d love to. 

Sina: If we get a write up for this call, it might help to have some discreet examples, possibly two or three for each of the distinctions we are raising and to figure out if further distinctions are worth having to help guide some of the considerations we’re making and for us to consider an accessibility strategy.

Jason: I think that’s a good idea, for the examples and for considering what the effect is of the distinction on the accessibility strategies for each of the categories and at that point we can have our analysis which could lead to some interesting findings. 

Charles: Does everyone have access to the GitHub repository? If not, email me at charlesl@benetech.org and I will make sure you’re in there so you can contribute. 

Jason: And there is a mailing list for further discussion if needed. 

Sina: When is our next call?

Jason: When do you think we will have generated a sufficient amount of issues or challenges to bring the group back together in real time.

Sina: First half of November, first half of December or January. I would argue the second week of December to keep momentum up, maybe 8, 9,10 or 11 to capture what we’ve done and lay plans for the new year. So let’s meet first and then report out to the Developers meeting.

Charles: I will be setting the date for the Developers meeting and then we can find a time for our D&D meeting. 
