**Our Goal: Contracts and Living Documents**

The essence of good object-oriented design is the **division of labor**. Each object has a clear responsibility and communicates with others only through established agreements—or **Contracts**. In the world of code, an interface specifies this contract, and the guarantee that this contract is fulfilled is the test code, which acts as a **Living Document**.

**The Reality: Unit Tests are Repetitive Patterns**

But what does it actually take to write this "living document"? The truth is, most unit tests are just repetitions of the same predictable pattern: set up mocks, inject dependencies, define behavior, execute the target method, and assert the outcome. This entire process is the boilerplate.

We spend more time writing the ceremonial setup code than defining the actual 'contract' we want to verify. Why should we have to write this predictable test code over and over again?

**Kontrakt's Solution: Don't Write Tests. Just Define the Contract.**

`Kontrakt` **offers a radical solution: What if you didn't have to write the unit test code at all?**

Our philosophy is that if a unit test follows a predictable pattern, the framework should write it for you. `Kontrakt` takes this to its logical conclusion. When you apply a `Kontrakt` annotation to your code, the framework **internally generates the necessary test code for you.**

**The core feature is what you don't see**. You are not shown the boilerplate mock setups, the `given/when` blocks, or the repetitive assertions. You are shielded from all of it. Instead, you are simply presented with the result: did your code meet the contract, or did it not?

For those who wish to see the underlying mechanics, a separate "reveal mode" annotation will be available. But the default, and the very heart of `Kontrakt`, is abstraction.

**One annotation is all it takes. Your unit test is done.**

`Kontrakt`'s goal is to completely automate the tedious cycle of writing pattern-based unit tests. We believe developers should be liberated from this ceremony, allowing them to focus solely on the true essence of their work: designing robust objects and defining the contracts between them.