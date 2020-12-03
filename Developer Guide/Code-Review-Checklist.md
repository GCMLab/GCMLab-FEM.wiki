To ensure that code is adequately reviewed by the team before merging into the development branch, the following guidelines are prepared. 

**Purpose**
* Does the feature have a narrow, well-defined, self-contained scope? If it is not clear, then communicate with the developer to figure this out. If it is too large of a scope, communicate with the developer to split the feature into multiple reviews. 
* Does the code accomplish the author's purpose?

**Implementation**
* Could you solve the problem shorter/easier/faster/safer yet functionally equivalent?
* Do you see the potential for useful abstractions?
* Is the functionality already provided by the existing code?

**Legibility and style**
* Can the concepts be grasped in a reasonable amount of time? Request code clarification, if necessary.
* Does the code follow a consistent style?
* Praise concise/readable/efficient/elegant code

**Maintainability**
* Read and run the test(s)
* Make suggestions on other useful test cases that can be run
* Leave feedback on code-level documentation, comments, and commit messages
* Refactoring: look for places where code repetition occurs and can be replaced with a function
* Suggest places where a reference to a book/paper could be added to assist other developers in grasping concepts

**Review Comments:** 
* Concise, friendly, actionable comments
* Critique the code, not the author
* Ask for clarification when something is unclear rather than assuming ignorance
* Avoid absolution judgment, i.e. "This can never work", "The result is always wrong"

Below is a sample code review comment, with example comments in brackets. Feel free to copy/paste it and modify it for each specific review. 

```
- [x] Reviewed function(s): [Name of function(s)] 
- [x] Ran test case(s): [Name of test case(s)]
* Purpose of the code: 
* Notes on implementation: [N/A if none]
   * [Consider creating a function to perform [TASKS]]
   * [Consider grouping the [VARIABLES] into a structure array]
   * [Consider changing the [MATRIX] into a sparse matrix]
   * [Consider using the [EXISTING FUNCTION] to perform [TASK]]
* Notes on legibility and style: [N/A if none]
   * [Request comments on [FUNCTION] lines [A]-[B]]
   * [Request consistent variable naming in [FUNCTION]]
   * [Request making function header for [FUNCTION] more detailed]
* Notes on maintainability: [N/A if none]
   * [Request more concise commit messages]
   * [Consider making function to perform [TASK]]
* Suggested test cases: 
   * [Test case to review functionality of [TASK]]
```

**Note for the developer:** 
Respond to all reviewer's comments, even if it is just to acknowledge them with 'ok'.