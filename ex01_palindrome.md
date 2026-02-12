-  STEP 1: PSEUDOCODE
 

```Python

FUNCTION is_palindrome(input_string):
    1. Remove spaces and punctuation
    2. Initialize two pointers: left = 0, right = length - 1
    3. WHILE left < right:
          IF character at left != character at right:
              RETURN False
          Increment left, decrement right
    4. RETURN True



-   STEP 2: PYTHON IMPLEMENTATION:

def Check(s):
    
    # Normalize string: remove spaces and punctuation
    s = s.replace(" ", "")
   
    # Initialize pointers
    left = 0
    right = len(s) - 1
   
    # Compare characters from both ends
    while left < right:
        if s[left] != s[right]:
            return False
            
        left += 1
        right -= 1
   
    return True

# Test cases
examples = ["racecar", "hello", "A man a plan a canal Panama"]

for word in examples:
    result = Check(word)
    print(f"'{word}, {result}'")





STEP 3 - REFLECTION

-   What did you learn from solving it before asking AI?

    I learnt some basic concepts in Python, as well as the fundamentals and the syntax that python uses. I also got to understand how functions really work in python and how to use them for various tasks when solving my coding problems.

-   How is your understanding different now?

    I would be sincere to say i was kind of scared of python at first but trying  to solve the palindrome function myself, I am more confident of myself in trying out new problems and I am willing to explore more problems in python. I can gladly say i understand better now.


-   Could you now write similar functions (e.g., reverse a string) without help?

    Having to face a similar chalenge to the palindrome function, i could try my best to solve it myself. Even though I may not be able to completely solve the problem, i really won't depend completely on AI.

