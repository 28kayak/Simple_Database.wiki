In part 3, we defined the size of the row in the following lines 

```c
const uint32_t ID_SIZE = size_of_attribute(Row, id);
const uint32_t USERNAME_SIZE = size_of_attribute(Row, username);
const uint32_t EMAIL_SIZE = size_of_attribute(Row, email);
const uint32_t ID_OFFSET = 0;
const uint32_t USERNAME_OFFSET = ID_OFFSET + ID_SIZE;
const uint32_t EMAIL_OFFSET = USERNAME_OFFSET + USERNAME_SIZE;
const uint32_t ROW_SIZE = ID_SIZE + USERNAME_SIZE + EMAIL_SIZE;
```
These definitions indicates that the table below:
|Column | Size(Byte) | offset | 
|--- | --- | --- | 
|id | 4 | 0 | 
|username|32|4|
|email|255|36 |
|total|291| NA |


