We do not have the classic MVP architecture, but still we have something MVP-like and our code could be classified into three categories: UI, Workflow and Domain Model.

- **UI** is everything that has xml layouts or _Canvas_
- **Domain Model** are the plain Java classes like Labyrinth, Ghosts, PacMan and MoveStrategies
- **Workflow** has some similarities with the Presentation from MVP. It binds Model with the UI and defines, how the UI is updated. In addition, it implement common "workflow" logic like managing frame-loop and updating Model on every frame. Furthermore, it makes use of general Android services like Resources, persistent Settings and Sound.

![foto 29 11 14 14 35 23](https://cloud.githubusercontent.com/assets/769371/5235664/3b9db6ec-780c-11e4-8dac-75719e105ec5.jpg)

Arrows stand for direct dependencies, i.e. for the dependencies where one class directly calls a method of another class.

## Domain Model ##

The _Labyrinth_ consists of cells and addresses the logic that calculates if there is some item in the cell - if it eatable or not, opaque or not etc. All other classes use _Labyrinth_ to understand where the object is and where it can move to. _Ghosts_ and _PacMan_ implement movement logic and _MoveStrategies_ control this logic.

- these are just plain Java classes
- they should be easy testable without much ado
- consequently, they should not depend on _import android.*_ . They should not use Resources or Canvas or whatever. The only exception is probably the Log.*.
- they depend neither on UI nor on Workflow. They depend on nothing.

## Workflow ##

The _PacmanActivity_ bootstrap the domain model and init the _GameplayView_. It manages the application **State** and starts the **FrameLoop**. On the every iteration of the _FrameLoop_, the _GameLogicHandler_ decides, what changes should be made on the Domain Model.

The _Workflow_ also uses **EventManager** as a mediator between other parts of the project, eventing helps us to decouple code. 

- Workflow Logic may directly reference android services
- _PacmanActivity_ and _GameLogicHandler_ both have access to everything from Domain Model.
- _GameLogicHandler_ sends events that will be handled by PacmanActivity (start new level, PacMan dead). The _GameLogicHandler_ may not pause the FPS-loop, save/load the state and should not reference the PacmanActivity. But I am still not sure if eventing here is the method of choice.

## UI ##

The **GameplayView** is nicely decouples from everything and communicates with other components over events. It should broadcast the screen size or touch evens, draw game characters and invalidate some parts of it. The Views for the Labyrinth, Ghosts and PacMan are children of the GameplayView and reference respective model classes.


## EventManager ##

_EventManager_ can be used as a mediator to decouple components. Consequently, if some components must be coupled anyway, the _EventManager_ should not be used. E.g. _GameLogicHandler_ has references to all Domain Model classes. We should not use Events to update Ghosts of PacMan. GameLogicHandler should call Ghosts directly.

