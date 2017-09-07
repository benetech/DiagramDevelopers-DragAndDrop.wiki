# Classifying Drag and Drop Interactions
Drag and drop interaction is an instance of direct manipulation: the user moves an on-screen object from a source (starting position) to a destination (final position). This operation can be performed by the user directly if a pointing device or touch input can be controlled with sufficient precision to allow both the source (hence the object to be operated upon) and the destination to be specified. The source, destination and object are typically displayed visually, but auditory or tactile output can also be provided, thus making the interaction non-visually accessible.

## Examples
* Drag and drop interaction with a mouse or touch screen, coordinated with a visual display.
* Drag and drop interaction with speech output (e.g., reading the objects encountered as the user finds the source location, the objects passed over as the object moves, and the destination). This can be effectively implemented on a touch screen.
* Drag and drop interaction on a dynamic tactile graphics display, with touch or mouse input and tactile output. (It isn't clear whether this has actually been implemented. The tactile display developed by Metec/University of Stuttgart? in the 1980s should be capable of it, as should be the [anticipated display device](http://www.orbitresearch.com/graphiti.php) currently under development by Orbit Research.)

## Enhancing Visual Drag and Drop Interactions

Users who encounter difficulty with fine motor control or who have a vision impairment that makes small objects difficult to distinguish without enlargement can be expected to benefit from constraints on the minimum visual size of sources and destinations. For further details, see the "target size" proposal which is under consideration for inclusion in [Web Content Accessibility Guidelines (WCAG) 2.1](https://www.w3.org/TR/WCAG21/).

## Keyboard Access
The operation can be performed via a keyboard. To achieve this, a key (e.g., space bar or enter) is assigned to the operations of selecting a source and selecting a destination, respectively. Additional keys (typically arrow keys, possibly supplemented by application-specific shortcuts) alter the position of the object. In some applications, the keyboard user need only specify the source and the destination, whereas in other applications the path to the destination, including objects traversed along the route are significant. [We need good examples of the latter.]

If the path from source to destination is significant, then it is necessary to complicate the keyboard interface. The best design to adopt depends on the nature of the interaction, including the actions that can be performed along the route.

In some applications, the velocity of the user's action (i.e., the timing of the direct manipulation) contributes to the effect. Examples can be found in educational simulations. Although the intervals between keystrokes can be timed, doing so violates the restriction established by [Web Content Accessibility Guidelines 2.0](https://www.w3.org/TR/WCAG20/), success criterion 2.1.1, on relying upon keyboard timing data in user interfaces. This restriction is intended to support assistive technologies that operate by simulating keystrokes. Thus, an alternative solution for keyboard users is needed to applications that depend on the speed of the user's drag and drop action.

Keyboard access becomes tedious for the user if the number of potential sources and destinations is large (e.g., moving an object on a plane in an educational game or simulation). This problem is amplified if a screen reader is to be used, as it is not possible to gain a quick overview of the available sources or destinations, and navigating among them can be a slow process with output in speech or braille. If the number of drag and drop operations required to complete a task is large, carrying them out with a keyboard interface likewise becomes significantly time consuming. If a screen reader is used, the time taken to complete the task is further increased by the need to review the available objects to be dragged and dropped, including the effects of previous such operations.

## Speech Input
To support speech input, the user needs to be able conveniently to refer to the object which is to be manipulated, and to specify the destination. Where the presentation of the user interface makes this difficult to achieve, an alternative means of requesting the desired operation must be provided. For example, selecting from among a large number of objects located in a plane is difficult to do via speech input unless the coordinates or other means of reference are readily obtainable.

## Support for Screen Readers
This support has largely been addressed in the preceding sections. Suitable widget roles, accessible descriptions, etc., need to be associated with all of the components of the user interface, and changes in state resulting from the user's actions must be properly reported to the screen reader via the platform accessibility API. The accessible name of each source or destination must be sufficient to make it easily identifiable for the purpose of selection.

## When to Use the Drag and Drop Metaphor
[To be completed.]

## References
