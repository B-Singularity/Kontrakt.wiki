**Our Goal: Contracts and Living Documents**
The essence of good object-oriented design is the **division of labor**. Each object has a clear responsibility and communicates with others only through established agreements—or **Contracts**—without needing to know their internal details.

In the world of code, an interface is the tool that specifies this contract. The guarantee that this contract is actually being fulfilled is the test code, which acts as a **Living Document**.

**The Reality: Annoying, Repetitive Work**

But what does the process of writing this "living document" look like in reality? Consider writing a perfectly ordinary unit test to verify that a `Service` object's `doSomething()` method behaves according to its contract. The workflow is almost always the same:

1. Create a mock object for the `Repository` that the `Service` depends on.

2. Create an instance of the `Service`, manually injecting the mock object.

3. Use `given/when` syntax to define how the mock object will behave in a specific scenario.

4. Finally, call the `doSomething()` method you actually want to test.

5. Use a `verify` statement to check if a specific method on the `Repository` was called correctly.

6. Use an `assert` statement to declare that the result of `doSomething()` matches the contract.

This process is a repetition of the exact same pattern. And frankly, **it's tedious boilerplate**. We spend more time and mental energy on the setup (steps 1, 2, 3) than on the actual essence of the test: **verifying the contract** (steps 4, 5, 6).

**Kontrakt's Solution: Focus Only on the 'Contract'**

`Kontrakt` **was born to automate this tedious and repetitive setup work.**

Creating mock objects, instantiating the test target, injecting dependencies... delegate all of this repetitive work to the framework. `Kontrakt` will handle it for you.

The developer only needs to **focus on the 'contract' itself that they want to verify**. Under what conditions should a result be asserted? What interactions should be guaranteed? This is the essence of testing.

**Kontrakt** pursues the object-oriented ideal of being "contract-centric," but its starting point is the most realistic problem: **developer annoyance**. Through Kontrakt, we aim to provide an environment where developers are liberated from repetitive setup tasks, allowing them to immerse themselves in the most important thing: **verifying the contract**.