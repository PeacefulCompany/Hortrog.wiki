# How It Is Going to Work
## Rendering
![image](https://github.com/Questionable-Engineering-Decisions/Hortrog/assets/25525445/c61cea01-0a06-4087-b277-5e8fc831f225)


In development, we discovered a need to decouple the behaviour of the objects from the way they are represented. To this end, we used a Factory Method on data objects that would produce a visual representation of the object. However, we also found that we needed a way to attach additional behaviour to Graphic objects (e.g. being clickable or drawing a frame around a sprite). For this reason, we used a Decorator to attach these additional responsibilities on-the-fly, with an option to "un-decorate" a graphic where appropriate.

With this structure, each object in the application that can be drawn to the screen will have a corresponding `Graphic` that will be returned from `createGraphic()`. It's worth noting here that - to appropriately display the object - a wide interface is required between the object and its graphic.

> [!WARNING]
> If the classes are left as-is, this would require multiple inheritance. Would this be a good idea, granted we limit it to behaviour-only inheritance (i.e. interfaces)? 

## Menu Navigation (incomplete) 

![Menu_Command](https://github.com/Questionable-Engineering-Decisions/Hortrog/assets/91849806/ed7daadd-a31c-44a4-8cf9-facf3fa026c3)
Furthermore, we need a way to parameterize requests for different actions that need to be performed on different objects in the game, using the Command pattern we can easily encapsulate a request as an object and use it throughout the game loop with the invoker object invoking all the needed commands. 

## Order Decorator for Food and Drinks
![Food_Order_Decorator](https://github.com/Questionable-Engineering-Decisions/Hortrog/assets/91849806/8aaf810a-baf0-4c50-8218-7711c4b36b95)
Additionally, Creating multiple different foods and drinks can be challenging, thus using the decorator pattern it can be a simple process to attach different order specifications to the food and drinks. 

## Kitchen and waiter Collaboration (incomplete)
![image](https://github.com/Questionable-Engineering-Decisions/Hortrog/assets/132266852/815bf18f-d6ee-470e-98f5-6d0cfd19f9eb)

The kitchen is the concreteSubject and Waiter is a concreteObserver.

The idea behind this is that when food is ready to be delivered, the waiters are notified to collect.

This will follow the push strategy; any waiter will take whatever food as been marked as ready and deliver it to a table.

## Kitchen Work-flow
![image](https://github.com/Questionable-Engineering-Decisions/Hortrog/assets/81089003/fc24649b-54e7-4bf0-971f-7196e407b103)
Activity Diagram