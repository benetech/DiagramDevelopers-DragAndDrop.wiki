# Drag and Drop Minutes: December 1, 2016

## Attendees:
Charles, Amaya, Jason, Nirupa, Wayne, Jason S., Sina, Jessie, Bruce, Lisa

Regrets:Derek, Rob 

## Action Items:

* Wayne will review Jason’s document on Wiki and provide feedback
* Jason will review Wayne’s document
* Charles will put Wayne’s document on the wiki 
* Charles and Jason will work on preliminary list discussion to get the first of the examples in place. 
* Charles will work on scheduling
* Jason will pull our examples from his document and send to the list for feedback and agreement before the small groups meet. 

## Discussion

Jason W: Following the last meeting I wrote a brief document that was posted to the Wiki which is a summary of our ideas about drag and drop interactions and how to make them accessible. It was put there to enable others to improve on it. So if there is anyone who wants to do that, or who has reviewed it and wants to take action on it, it is available. One of the issues we identified that could benefit from additional thought is when it’s appropriate to implement a specific interface. 
Wayne has been making connections with user interfaces that require people to reorder the objects. But that isn’t the only case where that problem arises. So having a stronger notion of when it’s appropriate to use this kind of interaction is a good thing. The path to the destination, from the source to the destination, the physical interactions with objects encountered on the route are significant. I didn’t have very good examples of those kinds of cases and I think it would be useful to elaborate those further and see if we need to categories them in a more fine grained way. 

Charles: we will be having a workshop and will reach out to see who would like to participate in. We have a limited amount of funding if people are interested in it. It will be a one day hack-a-thon on interactives at CSUN. There will be no need to 
register through CSUN. It’s through Benetech itself and I will be sending out a message about it to our various developer groups, and drag and drop will be one of the areas we will be talking about. I will set up a GitHub repository for the entire day so if you’re interested we’d love to have you. Last year we did one on math, this will have a broader focus on different types of inter-actives. 

Sina: I had a question about Wayne’s document. The point was to exemplify one task?

Wayne: yeah, I kind of went back and read my comments and it said if you have exchange and basically that’s your only operation, then you’re going to have a more complex option than if you have an idea that is a global look at the list making large exchanges. And then you’re approaching some of the more parallel algorithms. That was the point of the whole thing. And so I haven’t had a chance to finish hit, but the idea would be to decide if we allow a long distance perception option for people with screen readers. There are some things we could do that would speed that up for people who are blind.

Sina: you were rather kind in your example. In real world cases there could be fifteen even twenty items. So what I think would be wonderful here is to use this as an example and to realize that there are a lot of sub tasks that need to occur, one of which is how many items are there? Cardinality, ordinality, etc. And then realize that there are insights we could provide in terms of affordances that would facilitate this in an easier way. For example, taking the idea of multi-select and applying it to drag and drop. So if we consider that drag and drop has some cost, it would be minimal to a sighted user with no motor impairments. Should we do a task breakdown of what it would take to sort those objects for an eyes free user.

Wayne: That’s what I was thinking. I put this example because it’s big enough to make the point, but small enough that you could analyze it. 

Jason: I’ve encountered this problem in different ways, one is an accessible voting system where you have to ordercandidates on a ballot. You can have more than 70 options. In every caseI encountered they turned it into a selection process, so you select your first preferenceand thenit becomes an n-1 selection problem. So it’s one way to do it, but it does impose on the user a certain algorithmfor solving the sorting problem. 

Wayne: that was one of the things I was trying to get out here, without all the complexity. And Jason, when you read over it, I put p where you can perceive and m when you have to keep an immediate memory. 

Jason: I’llhave a look at it and I’m very interested. We have action items to think through the paths on my document and how to move ahead with that analysis.  We got a document from Rob on game interfaces and how they utilize drag and drop interactions. 

Sina: Thequestion I haveregarding the document, is if it’s only for internal use right now, or are we thinking it could serveas a contextual framework for presenting.Jason: I’mwilling to do that, depending on quality considerations.

Sina: are we placing restrictions, conceptual or otherwise, on the things we are looking at when coming up with potential solutions for the sorting problem. There are real world considerations we should be cognoscenteof. Is that the type of thing 
we want to consider? Or dowe wish to place restrictions on a UI consideration, contentmodel consideration, the fact that a dynamic interface won’t be possible, etc. 

Jason: I think that’s a great place to discuss. It seems to me those are the kind of considerations that should be drawn out in the document, so if you’re implementing in different circumstances, list what the considerations are. 

Sina: we may want to spend a little time thinking of those categories so have call outs for them for any solution that is discussed. It can be down the road since it’s not a criteria for exploring the problem space, but it will come up with synthesizing recommendations.

Jason: when you look at a draft of the ongoing work and you notice and of these considerations that’s a good option to make them obvious. Wayne: I think as we start gathering the examples we will come up with someof these boundaries. This falls under this category. I think we’ll start seeing them better. 

Jason W.: It seems to me that we should make a general call for everyone inthe meeting and on the listto start thinking about examples that they are aware of that will fit into the categories we’ve define or would challenge or extend the ideas we’re documenting. 

Wayne: I’ve already gotthe Pearson developers thinking about it. 

JasonW: the next major items to look at are follow up actions and next moves. Is there anything else that anyone would like to introduce at this point? Sina: them thing I’m eager to jump into is a discussion around the considerations requiredfor the affordancesgoing back to the point of what we are trying to facilitate, becausethis has the potential to be quite broad. Maybe pick one example and do rapid prototyping. I think this might be good for an intense discussion as a smaller group which I’d be happy to lead. I’mimaging a one hour call where we note the problems that needto be addressed. 

Charles: I think that is a great idea Sina, I’d be interested in being part of it. So are you envisioning a screen sharing idea?

Sina: Something where we can sit down and take a look. Here is the toy example, there are five to ten items that need to be sorted in alphabetical way. This sort needs to occur for an eyes free student. What are the considerations? That will suss out review, where am I, where can I go from here, all of the standards and accessibility things. I’m hoping it willprompt some discussion around efficiency. Yes you could examineall twenty five possibilities, but maybe there are some better ways of doing this. There are a lot of discussions that could occur here, which leads to my questions about putting restrictionson scope of solutions. 

JasonW: If it’s a Benetech survey and they want you to order all of these preferences, then there’s no correct answer and it’s the same as a sorting problem. 

Wayne: I was thinking about five historical events that were close together and you could get confused about, as an example of you’re not sure what the sort is. You don’t have 1, 2,3,4,5. 

Sina: If I can offer an example, we could constrain that so it’s specific. What we could do is have 5 pairs and we simply say Alice is taller than Bob, and Joe is taller than Jim and Jim is shorter than Alice, than each pair needs to be reviewed as well as all of the other pairs. 

Wayne: Right, and you have to know if it’s transitive and all that.Bruce: that’s an excellent and idea. It’s an interesting and useful real world problem, but it’s not the only way drag and drop is used. So we want to distinguish between places where the task is sort and drag and drop is the UI method, and other circumstanceswhere the task is dragging and dropping. Jessie sent around an example from PhET, being able to drag things like rubbinga balloon against a wall with an image of a balloon and an image of a wall so you can see what happens to the chargesin it, and the task is explore by dragging or explore by moving, and I want to make sure we don’t latch on to the sort task as the exemplar.

Charles: I think it’s oneexample and then we will have follow up meetings to exploreothers like the balloon example. So we’ll start taking these and figuring outwhat the issues are, and categories and generalizationswe can make. And once we’ve done one example, we explore another. 

Sina: On our last call this was brought up. Some of this is coveredin Jason’sdocument. The destination matters, the path you took matters, there are several classes of drag and drop that are all in scope. So my question then becomes do we feel some are easier to tackle than others. Looking in retrospect, sort is actually somewhat difficult, verses draggingand droppingwhen the pathdoesn’t matter. Maybe we should focus on that at the beginningand then build up from there. 

JasonW: I tried to cover that inmy document. I invite people to expand on it. It would also be useful to have a good set of representative examples including some of those that have been mentionedbut developing them with examples would be good. And we could go through a series of analysisas a way of developing the conceptual material further. 

Charles: we can set up follow up meetings to discuss the ones that have been pointed outor that people have singled out and set up some small groups that are interested in them and want to noodle on the different topics. I’m not sure we would go to the point of coding it, or just talk about what we need to consider. Does that sound right?

Sina: The end goal to me, and maybe it’s something we should look for in the example, would be along the lines of old windows solitaire, because that implies multiple dimensions of sort. Face value matters, suit matters and it’s drag and drop. To me that would be the end case of exercising a lot of these interactions. 

JasonW: Or as one potentialWayne: The sorting problem demonstrates the differencebetween having a global view and a local view and what a huge difference that can make. I think something to facilitate long distanceviewing might be an important feature. 

JasonW: I think there is a more general problem here. There is a problem when it comes to people who are working with screen readers in complex interactions. Gaining that global understanding of all the components of the interface and what’s going on can be very difficult, even on something I wouldn’t think would be complicated, people who are un used to them can find them disconcerting. 

Charles: so it sounds like we need to set up some follow up meetings, probably starting with the easiest drag and drop that we can come up with and see what we can do there and then follow that up later with another topic, more complicated maybe, and start picking theseoff one by one. 

Sina: that sounds reasonable to me and I’m happy to help with those. I think we should possibly limit it for the purposes of rapid discussion and then report back to the group. I think a necessarypart of that is if it already existsin the wild in an accessible way, I w want to be aware of that before beginningthe discussion on what we can do to improve it. 

JasonW: and setting up the examples well ahead of time, so the concrete case is agreed by the whole group before the small group discusses. 

Charles: Who will be interested in the deep dive calls?

1. Nirupa
2. Jason S
3. Bruce
4. Sina5
5. Charles
6. Wayne
7. Jason W.

JasonW: Once examples are put down if there are discussion would prefer to be in rather than others let us know so we can accommodate that. 

Charles: Let’s take Jason’s document, pull outthe examples and send that to the list as bullet points to see what we are missing and which make the most sense.

Jason W: I’ll take an action item to do that.
