# The real question is not what we are going to do... but how we are going to do it
## The User Interface
We seem to have people in our group who are comfortable using GUI libraries. This is great. As a preliminary, however, we should get our game working with just terminal input at first. This is because we won't get any marks for how the game **looks**, but on the **patterns** we use and how well they are implemented.

## The "Backend"
We obviously have to use C++ and the process is pretty stock-standard at this point. .h file has a corresponding .cpp, etc. But I think we must first create a UML Class Diagram. If we do this first it means that we risk fewer mistakes being made over poorly communicated ideas as we will all be able to reference a single guide, i.e. the diagram, that we all agreed on beforehand.

## The Git & Doxygen Aspects
We must agree on how we will approach the use of Git. Do we branch per feature? per person? How do we test? Do we want to use Actions? etc. Additionally, we need to be on the same page with Doxygen. What will we document? All functions? or just the "important" ones.

# Rendering
![image](https://github.com/Questionable-Engineering-Decisions/Hortrog/assets/25525445/c61cea01-0a06-4087-b277-5e8fc831f225)


In development, we discovered a need to decouple the behavior of the objects from the way they are represented. To this end, we used a Factory Method on data objects that would produce a visual representation of the object. However, we also found that we needed a way to attach additional behavior to Graphic objects (e.g. being clickable or drawing a frame around a sprite). For this reason, we used a Decorator to attach these additional responsibilities on-the-fly, with an option to "un-decorate" a graphic where appropriate.

With this structure, each object in the application that can be drawn to the screen will have a corresponding `Graphic` that will be returned from `createGraphic()`. It's worth noting here that - to appropriately display the object - a wide interface is required between the object and its graphic.

> [!WARNING]
> If the classes are left as-is, this would require multiple inheritance. Would this be a good idea, granted we limit it to behavior-only inheritance (i.e. interfaces)? 

# Menu Navigation (incomplete) 
![Menu_Command](https://github.com/Questionable-Engineering-Decisions/Hortrog/assets/91849806/ed7daadd-a31c-44a4-8cf9-facf3fa026c3)
Furthermore, we need a way to parameterize requests for different actions that need to be performed on different objects in the game, using the Command pattern we can easily encapsulate a request as an object and use it throughout the game loop with the invoker object invoking all the needed commands. 

