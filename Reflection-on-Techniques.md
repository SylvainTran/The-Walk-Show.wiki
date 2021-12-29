This section is a self-interested experiment to explore how problem solving is carried through the design process and how it impacts it and vice-versa. We learn that the programming paradigms, solutions and implementation choices that we use may drive design decisions and vice-versa. To paraphrase from another class: the existence of increasingly complex requirements is possible because various paradigms provide
mechanisms to support their implementation. Since what we think to specify is possible by these paradigmatic mechanisms, it would be nice to track these mechanisms and see how they have impacted any specifications that are mapped from high-level design choices. This process may also useful for self-reference and to other people who may run into similar technical problems.

### Iteration 1

- Setting things On And Off
- World canvas vs overlay 
- Mesh changes
- Event-driven paradigm
- JSON file saving
- Decision to use MVC and its impacts

### Iteration 2
- Premature optimization, early generalization/abstraction problems
- Blender integration issues
- Cinemachine integration
- Enums

### Iteration 3
- JSON file loading: Serializing wrapper classes for array or list collection types, and inner classes
- Properties and serializing privates
- Event-driven patterns in Unity
- The New Input System
- GetComponent caching (specific inherited components vs. using GameObject)

### Iteration 4
- UI runtime instantiation problems (parenting and object vs. world coordinates, rectTransform anchors, pivots, local vs. global transformations in hierarchical modelling)
- Static (pre-edited in hierarchy) caching (using the editor)
- Scriptable objects, inversion of control/decoupling
- Passing messages to objects vs. events
- Extending event args, attaching delegates to UI elements using event ids

### Iteration 5
- Using Action method pointers in C#
- Callback pattern with method pointers
- Data Structures and Game Design: Graphs, queues, trees and their influence on design
- Method groups vs. actions?
- Using dictionaries / maps to retrieve key data

### Iteration 6
- Bits of functional programming
- Delegates
- Shorter code
- Game AI programming: Vectors galore
- Unity's Navmesh problems nightmare: Navmesh agent setup, new targets outside of navmesh, etc.
- Problems with Wandering behaviours
- Yield Return Wait Until (Predicate)
- Behaviour Cooldowns
- Local vs. World Transform Matrices used in navigation
- Gracefully handling failed game AI behaviours/actions?
- Constraining agent navigation to quadrants/ hybrid waypoint and wandering
- Actor collision physics
- States/routines
- Priority actions 
- Yielding IEnumerator coroutines
- Physics Overlap vs. Colliders for AI
- Unity Webserver for WEBGL
- Foxing animations

### Iteration 7
- Secondary Game Engine vs. Primary Game Engine
- Unity's UI Toolkit (formely UI Elements) and UI builder: CSS/HTML and Jquery in Unity vs. Unity UI (using gameobjects)
- Observer, Command, Singleton patterns