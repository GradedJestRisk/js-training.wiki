= A note =
Object oriented is considered here to imply:
* objects
* message passing

There's not explicit referral to inheritance.

<blockquote>
Alan Kay, who coined the OOP, that object-oriented programming is more about messages than objects. The key is that programs are designed as a set of objects that communicate through messages. In many languages a message is referred to as a polymorphic method call. 

When:
* a message is sent to an object;
* the object hasn't a method matching the message's signature;
then
* in a class-based language (eg. Smalltalk), check (recursively) if any of the object's base classes contains a method matching the method signature
* in prototype-based language (eg. JavaScript), a pattern known as delegation is used to transfer control to another object, known as a prototype.
</blockquote>

[https://softwareengineering.stackexchange.com/questions/270646/does-object-orientation-require-the-concept-of-inheritance Source ]

= Gather state and behaviour : an object = 

= Polymorphism =

= Templating =
In JS, an object include:
* behaviour, in function;
* state, in primitive values.

If you create more than on object, you may want these objects to:
* share behaviour (function)
* not to share state.

You can accomplish:
* this
* prevent object state corruption 
with function only, [https://github.com/GradedJestRisk/js-training/blob/master/vanilla/src/object.test.js#L222 see here].

= performance issues = 

However, if you want to store the behaviour (function) once, to save space in memory, you'll have to rely to  language-dedicated feature: 
* the <code>new</code> operator
* constructor functions.

Constructor functions are functions that are used to construct new object:
* specify behaviour
* describing state.

The <code>new</code> operator is used to create new instances based off a constructor function. Then, the constructor function that instantiated the object is called a prototype.

To implement prototype, see [https://github.com/GradedJestRisk/js-training/wiki/ECMA#prototype here]

<blockquote>
JavaScript classes, introduced in ECMAScript 2015, are primarily syntactical sugar over JavaScript's existing prototype-based inheritance. The class syntax does NOT introduce a new object-oriented inheritance model to JavaScript
</blockquote>
[ https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Classes Source: MSDN]