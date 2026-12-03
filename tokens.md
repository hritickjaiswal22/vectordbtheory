# What are tokens ???

**Tokenization** - is the process of breaking down raw data into tokens.

3 Types of tokenization 

1. Character tokenization
2. Word tokenization
3. Subword tokenization (Most used)

![[Pasted image 20261202074642.png]]
![[Pasted image 20261202082036.png]]

See LLMs don't understand english language what they understand well numbers (like key value pairs number and corresponding word)

Therefore tokenization is used to convert those english text to array of numbers or **token ids**.

![[Pasted image 20261202082721.png]]

**So that is why the charge ($) while using LLMs is not by text size or word size or etc but token wise because the LLM breaks the text into tokens which are then processed.** 
**And subword tokenization important because well while natural language conversation , humans generally mix and match various words and use them together so for the llm to be able to understand and converse in that language subword tokenization is used**.

![[Pasted image 20261202083405.png]]

The entire request and response tokens move toward the total cost incurred.

Total Cost = Input Token + Output Token