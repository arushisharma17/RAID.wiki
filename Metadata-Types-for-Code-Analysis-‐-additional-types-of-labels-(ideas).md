
# Metadata Types for Code Analysis

## Token-Level Metadata

| **Metadata Type**          | **Description**                                                                                      | **Example**                          | **Relevance**                                                                                   |
|----------------------------|------------------------------------------------------------------------------------------------------|--------------------------------------|------------------------------------------------------------------------------------------------- |
| **Token Type**             | The classification of the token (e.g., function, variable, keyword)                                 | `Function`, `Variable`, `Keyword`   | Helps identify the nature and role of each token within the code.                             |
| **Token Name**             | The actual name of the token (e.g., function name, variable name)                                   | `add`, `result`                     | Provides clear identification of code elements, facilitating understanding.                    |
| **Line Number**            | The line in the source code where the token appears                                                 | `1`, `2`                            | Useful for locating tokens within the source code, aiding debugging and reviews.              |
| **Column Number**          | The column position of the token in the line                                                        | `4`, `11`                           | Enables precise positioning of tokens, which is helpful in analyzing code layout and formatting. |
| **Scope**                  | Indicates whether the token is in a global or local scope                                           | `Global`, `Local`                   | Important for understanding the visibility and lifetime of variables and functions.            |
| **Parent Node Type**       | The type of the parent node to provide context about where the token is used                        | `FunctionDef`, `Assign`, `If`       | Provides context that helps interpret the role and significance of the token in control flow.  |
| **Data Type**              | Identify the data type for variables and function return types                                        | `int`, `str`                        | Essential for type checking, enforcing constraints, and understanding data manipulation.       |
| **Type Annotations**       | Extract type hints or annotations associated with parameters and return types                       | `a: int`, `-> int`                 | Enhances readability and helps with static analysis and type inference.                        |
| **Sibling Node Types**       | The type of the sibling nodes to provide context about where the token is used                        |        | Provides context that helps interpret the role and significance of the token in control flow.  |

## Phrase-Level Metadata

| **Metadata Type**          | **Description**                                                                                      | **Example**                          | **Relevance**                                                                                   |
|----------------------------|------------------------------------------------------------------------------------------------------|--------------------------------------|-------------------------------------------------------------------------------------------------|
| **Control Structures**     | Identify if the token is part of a control structure (e.g., `if`, `for`)                           | `if`, `for`                         | Critical for understanding the flow of control within the program.                             |
| **Loop Information**       | For loop constructs, extract the loop variable and range                                            | `for i in range(10)`                | Provides insight into iteration logic, which is vital for algorithm analysis.                  |
| **Docstring Metadata**     | Extract any docstrings associated with functions, classes, or methods                               | `"Adds two numbers."`              | Useful for documentation and understanding the intended functionality of code elements.        |
| **Comment Metadata**       | Collect information from inline comments, including their location and content                      | `# sum the inputs`                  | Helps understand developer intent and reasoning behind specific code decisions.                |
| **Function Call Dependencies** | Gather information about what other functions or methods are called and their relationships      | `add(a, b)`                         | Useful for understanding code interdependencies and call hierarchies.                         |

## Block-Level Metadata

| **Metadata Type**          | **Description**                                                                                      | **Example**                          | **Relevance**                                                                                   |
|----------------------------|------------------------------------------------------------------------------------------------------|--------------------------------------|-------------------------------------------------------------------------------------------------|
| **Nesting Depth**          | Measure the nesting depth of constructs to assess how deeply nested the logic is                     | `Nesting Depth: 2`                  | Important for understanding code readability and potential complexity.                          |
| **Cyclomatic Complexity**  | Calculate the cyclomatic complexity of functions to gauge complexity and maintainability             | `Cyclomatic Complexity: 3`          | Indicates the complexity of code paths, helping assess maintainability and testing effort.     |
| **Execution Time**         | If profiling data is available, include execution time for functions                                 | `Execution Time: 150ms`             | Helps identify performance bottlenecks in code execution.                                     |
| **Memory Usage**           | Include memory usage metrics if profiling data is available                                          | `Memory Usage: 50MB`                | Important for resource management, particularly in large applications.                         |
| **Version Information**     | If available, extract version control information related to the specific file being analyzed       | `commit hash: abc1234`              | Important for tracking changes and understanding the evolution of the code.                    |
| **Change History**         | Track changes to specific functions or variables across versions                                     | `Function add() changed in v1.1`    | Helpful for maintaining code history and understanding refactoring decisions.                   |
| **Imports**                | List any imports at the beginning of the file, including modules and specific functions/classes      | `import numpy as np`                | Identifies dependencies, crucial for understanding the code’s environment.                    |
