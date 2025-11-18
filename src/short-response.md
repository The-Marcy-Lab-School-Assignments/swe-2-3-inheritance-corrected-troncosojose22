# Short Responses

For this short response assignment, aim to write a response with the following qualities (your instructor will give you feedback on these areas):
- [] Addresses all parts of the prompt
- [] Accurately uses relevant technical terminology
- [] Is free of grammar and spelling mistakes (double check with grammarly!)
- [] Uses markdown to enhance readability (preview in VS Code with Command/Control + Shift + V)
- [] Is easy to comprehend

For each prompt below, write your response in the space provided. Aim to answer each prompt in 2-5 concise sentences. Make sure to preview your markdown to check how it is rendered before submitting.

## Prompt 1

In your own words, define what **inheritance** is in object-oriented programming. Then, explain what benefits it provides to developers who use it. Consider what problem it solves — what would be harder or messier without inheritance?

## Response 1
In **object-oriented programming** inheritance is a process where a new **class** acquires the **properties** of its **superclass**. This makes our code become reusable, for example we can create a class called `Vehicle` and create a **subclass** called `Car`, that will **inherit** all of the properties from its superclass. This would become harder to replicate, and take more time if we didn't use inheritance.

---

## Prompt 2

Consider these classes:

```js
class Animal {
  eat() { return "eating"; }
}

class Dog extends Animal {
  bark() { return "woof"; }
}

class Puppy extends Dog {
  play() { return "playing"; }
}

const rex = new Puppy();
```

Explain what happens when `rex.eat()` is invoked. In your answer, describe the role of **inheritance** and the **prototype chain**.

## Response 2
When `rex.eat()` is invoked, we are checking the **prototype chain** to find that **method**. Since `rex` is an **instance** of `Puppy` its prototype chain goes up like the following: `Puppy.prototype` => `Dog.prototype` => `Animal.prototype` => `Object.prototype`.

The first place where we can find the `eat()` method is inside of the `Animal` class prototype, so that method would be invoked. This is all possible because of inheritance, since both `Dog` and `Puppy` are **subclasses** of `Animal`.

--- 

## Prompt 3

Look at these classes:

```js
class Employee {
  constructor(name, salary) {
    this.name = name;
    this.salary = salary;
  }
  getDetails() {
    return `${this.name} earns $${this.salary}`;
  }
}

class Manager extends Employee {
  constructor(name, salary, department) {
    // YOUR CODE HERE
    super(name, salary)
    this.department = department;
  }
  getDetails() {
    // YOUR CODE HERE - should include both the Employee details 
    // AND the department info
    return `${super.getDetails()} and manages the ${this.department} department`
  }
}
```

Complete the `Manager` class by filling in the `constructor` and `getDetails` methods. Explain why you need to use `super` in each method and what would happen if you didn't use it.

## Response 3

We need to use the `super` **keyword** in order to utilize the **properties** that are being inherited from the **superclass** `Employee`, otherwise there would be no point in using **inheritance** since we would be rewriting all of the code. If we don't use the `super` keyword inside of our **constructor** and try to initialize already existing properties we will get an error.