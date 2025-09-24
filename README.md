# EXPERIMENT - RECURSION IN C++

## Aim: To study and implement the concepts of recursion and recursive algorithms in C++.

## Apparatus: VS Code or Online C++ Compiler

## Theory:

**Recursion** is a fundamental programming technique where a function calls itself to solve a smaller instance of the same problem. It is a powerful method for solving complex problems by breaking them down into simpler, similar subproblems. Recursion is widely used in computer science for algorithms involving trees, graphs, mathematical computations, and divide-and-conquer strategies.

### Key Concepts:

1. **Recursive Function**: A function that calls itself during its execution.
   ```cpp
   int factorial(int n) {
       if (n <= 1) 
           return 1;          // Base case
       else 
           return n * factorial(n-1);  // Recursive call
   }
   ```

2. **Base Case**: The condition that stops the recursion. Without a base case, the function would call itself infinitely.
   ```cpp
   if (n <= 1) 
       return 1;  // This prevents infinite recursion
   ```

3. **Recursive Case**: The part of the function where it calls itself with modified parameters, moving toward the base case.
   ```cpp
   return n * factorial(n-1);  // Function calls itself with n-1
   ```

4. **Stack Frame**: Each recursive call creates a new stack frame containing local variables and parameters, stored in the call stack.

### Recursion Syntax Pattern:

```cpp
return_type recursive_function(parameters) {
    // Base case - stopping condition
    if (base_condition) {
        return base_value;
    }
    
    // Recursive case - function calls itself
    return some_operation(recursive_function(modified_parameters));
}
```

### Types of Recursion:

1. **Direct Recursion**: Function calls itself directly
2. **Indirect Recursion**: Function calls another function which eventually calls the original function
3. **Linear Recursion**: Function makes only one recursive call
4. **Binary Recursion**: Function makes two recursive calls
5. **Tail Recursion**: Recursive call is the last operation in the function
6. **Head Recursion**: Recursive call is the first operation in the function

### Benefits of Recursion:

- **Problem Simplification**: Breaks complex problems into simpler subproblems
- **Code Elegance**: Often results in cleaner, more readable code
- **Mathematical Intuition**: Mirrors mathematical definitions (factorial, Fibonacci)
- **Tree/Graph Traversal**: Natural approach for hierarchical data structures
- **Divide and Conquer**: Essential for algorithms like merge sort, quick sort
- **Backtracking**: Useful for solving constraint satisfaction problems

### Disadvantages of Recursion:

- **Memory Overhead**: Each call uses stack memory
- **Performance**: Function call overhead can be expensive
- **Stack Overflow**: Deep recursion can exhaust stack memory
- **Debugging Complexity**: Can be harder to trace and debug

## Programs:

### 1. Factorial and Summation Calculator

---

**File:** `factorial_sum.cpp`  
**Experiment ID:** REC-01

**Description:** Demonstrates basic linear recursion by calculating both factorial and summation of a given number using recursive functions, showcasing how recursive calls build up solutions from base cases.

**Algorithm:**
1. **Factorial Function:**
   - Check if number is less than or equal to 1 (base case)
   - If yes, return 1
   - Otherwise, return number multiplied by factorial of (number-1)
   - Continue until base case is reached

2. **Summation Function:**
   - Check if number is less than or equal to 1 (base case)
   - If yes, return 1
   - Otherwise, return number added to summation of (number-1)
   - Continue until base case is reached

3. **Main Function:**
   - Prompt user to enter a number
   - Call both recursive functions with the input
   - Display both calculated results

**Key Learning:** Understanding basic recursion structure, base cases, and how recursive calls accumulate results through the call stack.

---

### 2. String Reversal using Recursion

---

**File:** `reverse_string.cpp`  
**Experiment ID:** REC-02

**Description:** Implements string reversal using recursive approach with character-by-character processing, demonstrating how recursion can traverse and process data structures in reverse order.

**Algorithm:**
1. **Length Function:**
   - Manually calculate string length by iterating until null character
   - Return the count of characters

2. **Reverse Function:**
   - Check if current index equals string length (base case)
   - If yes, return (stop recursion)
   - Otherwise, make recursive call with next index
   - After recursive call returns, print current character
   - This creates reverse order printing due to stack unwinding

3. **Main Function:**
   - Prompt user to enter a string
   - Calculate string length using helper function
   - Call reverse function with starting parameters
   - Display reversed string through recursive printing

**Key Learning:** Understanding how recursion can process sequences in reverse order through stack unwinding, and implementing helper functions for recursive algorithms.

---

## Key Learning Outcomes:

1. **Recursion Fundamentals**: Understanding the recursive function structure and call mechanism
2. **Base Case Design**: Learning to identify and implement proper termination conditions
3. **Stack Behavior**: Comprehending how recursive calls use memory stack and unwind
4. **Problem Decomposition**: Breaking complex problems into smaller recursive subproblems
5. **Mathematical Applications**: Implementing mathematical functions using recursive definitions
6. **String Processing**: Applying recursion to character-based data manipulation
7. **Memory Management**: Understanding stack memory usage and potential overflow issues
8. **Algorithm Analysis**: Comparing recursive vs iterative approaches for efficiency

## Applications:

- **Mathematical Computations**: Factorial, Fibonacci, power calculations, GCD/LCM
- **Tree Traversal**: Binary tree traversal (inorder, preorder, postorder)
- **Graph Algorithms**: Depth-first search, pathfinding, cycle detection
- **Sorting Algorithms**: Merge sort, quick sort, heap sort implementations
- **String Processing**: Palindrome checking, string reversal, pattern matching
- **Fractals and Graphics**: Generating recursive patterns and fractal geometry
- **Game Development**: Minimax algorithms, game tree traversal, AI decision making
- **File System Navigation**: Directory traversal, file search operations

## Advantages of Recursion:

- **Code Simplicity**: Often more concise and easier to understand than iterative solutions
- **Natural Problem Solving**: Maps directly to recursive problem definitions
- **Elegant Solutions**: Particularly effective for tree and graph-based problems
- **Mathematical Correspondence**: Aligns with mathematical recursive definitions
- **Divide and Conquer**: Essential for many efficient algorithmic strategies
- **Backtracking Support**: Natural fit for problems requiring backtracking
- **Functional Programming**: Fundamental concept in functional programming paradigms

## Important Concepts:

- **Call Stack**: Memory structure storing function calls and local variables
- **Stack Overflow**: Error occurring when recursion depth exceeds stack limit
- **Tail Call Optimization**: Compiler optimization for tail recursive functions
- **Memoization**: Technique to cache recursive function results for efficiency
- **Dynamic Programming**: Using recursion with memoization to solve optimization problems
- **Tree Recursion**: Functions making multiple recursive calls (like Fibonacci)
- **Mutual Recursion**: Two or more functions calling each other recursively

## Best Practices:

- **Always Define Base Case**: Ensure every recursive function has a clear stopping condition
- **Progress Toward Base Case**: Make sure each recursive call moves closer to termination
- **Avoid Deep Recursion**: Be mindful of stack limitations for large inputs
- **Consider Iterative Alternatives**: Sometimes iteration is more efficient than recursion
- **Use Helper Functions**: Employ additional parameters through helper functions when needed
- **Memory Optimization**: Consider tail recursion and compiler optimizations
- **Test Edge Cases**: Verify behavior with boundary values and empty inputs

## Common Recursion Patterns:

- **Linear Recursion**: Single recursive call (factorial, sum, countdown)
- **Binary Recursion**: Two recursive calls (Fibonacci, binary tree operations)
- **Tail Recursion**: Recursive call is the last operation (optimizable by compilers)
- **Head Recursion**: Processing happens after recursive call (reverse printing)
- **Tree Recursion**: Multiple branching recursive calls (tree traversal)
- **Nested Recursion**: Recursive calls with recursive arguments (Ackermann function)

## Recursion vs Iteration Comparison:

| Aspect | Recursion | Iteration |
|--------|-----------|-----------|
| **Memory Usage** | Higher (stack frames) | Lower (single loop variables) |
| **Performance** | Function call overhead | Direct execution |
| **Code Readability** | Often more elegant | Sometimes more verbose |
| **Problem Solving** | Natural for tree/graph problems | Better for simple counting |
| **Stack Overflow Risk** | Yes, for deep recursion | No |
| **Debugging** | Can be complex | Usually straightforward |

## Mathematical Recursion Examples:

```cpp
// Fibonacci sequence
int fibonacci(int n) {
    if (n <= 1) return n;
    return fibonacci(n-1) + fibonacci(n-2);
}

// Greatest Common Divisor (Euclidean algorithm)
int gcd(int a, int b) {
    if (b == 0) return a;
    return gcd(b, a % b);
}

// Power calculation
int power(int base, int exp) {
    if (exp == 0) return 1;
    return base * power(base, exp-1);
}
```

## Stack Trace Example (Factorial):

```
factorial(5) calls factorial(4)
factorial(4) calls factorial(3)
factorial(3) calls factorial(2)
factorial(2) calls factorial(1)
factorial(1) returns 1
factorial(2) returns 2*1 = 2
factorial(3) returns 3*2 = 6
factorial(4) returns 4*6 = 24
factorial(5) returns 5*24 = 120
```

## Common Recursion Mistakes:

- **Missing Base Case**: Leads to infinite recursion and stack overflow
- **Incorrect Base Case**: Wrong stopping condition causing incorrect results
- **Not Progressing**: Parameters don't move toward base case
- **Multiple Base Cases**: Complex conditions that don't cover all scenarios
- **Stack Overflow**: Attempting recursion with very large inputs
- **Inefficient Recursion**: Not considering memoization for overlapping subproblems

## Optimization Techniques:

- **Memoization**: Cache results to avoid redundant calculations
- **Tail Call Optimization**: Compiler optimizes tail recursive functions
- **Iterative Conversion**: Convert to iterative form when recursion is inefficient
- **Dynamic Programming**: Bottom-up approach using recursion principles
- **Lazy Evaluation**: Compute values only when needed
- **Stack Size Adjustment**: Increase stack size for deep recursion when necessary

## Testing Recursive Functions:

- **Base Case Testing**: Verify correct behavior for stopping conditions
- **Single Step Testing**: Test one recursive step at a time
- **Boundary Testing**: Test with edge values (0, 1, negative numbers)
- **Large Input Testing**: Verify behavior with inputs that might cause stack overflow
- **Trace Debugging**: Use debugging tools to trace recursive calls
- **Unit Testing**: Write comprehensive test cases for all scenarios