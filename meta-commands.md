# meta-commands 

sqlite support some meta-commands that starting with `.` such as:
- .exit 
- .table 
- .show 
- and so on

in the beginning of part2, we refactor some main function by breaking things in two parts.
1. Reduces the complexity of each parts
2. Allows compiling common queries once and caching the bytecode for improved performance. 

Based on the second purpose of refactoring, we changed the main function as:

