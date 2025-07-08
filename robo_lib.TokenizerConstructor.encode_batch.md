TokenizerConstructor.**encode_batch**(**inp**, **max_length**=None)  
  
tokenizes the input string into a list of integers representing the input string's constituent tokens.

## Parameters
**inp** : list[str]  
list of input strings to be tokenized in parallel
&nbsp;
&nbsp;
**max_length**:int
maximum length of token sequences. If length > max_length, data is truncated
## Returns
list[list[int]]