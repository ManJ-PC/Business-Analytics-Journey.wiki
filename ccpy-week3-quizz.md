Final:
`def is_palindrome(input_string):
    # Two variables are initialized as string date types using empty 
    # quotes: "reverse_string" to hold the "input_string" in reverse
    # order and "new_string" to hold the "input_string" minus the 
    # spaces between words, if any are found.
    new_string = ""
    reverse_string = ""

    # Complete the for loop to iterate through each letter of the
    # "input_string"
    for letter in input_string:

        # The if-statement checks if the "letter" is not a space.
        if letter != " ":

            # If True, add the "letter" to the end of "new_string" and
            # to the front of "reverse_string". If False (if a space
            # is detected), no action is needed. Exit the if-block.
            new_string = new_string + letter
            reverse_string = letter + reverse_string

    # Complete the if-statement to compare the "new_string" to the
    # "reverse_string". Remember that Python is case-sensitive when
    # creating the string comparison code. 
    if new_string.strip().lower() == reverse_string.strip().lower():

        # If True, the "input_string" contains a palindrome.
        return True
		
    # Otherwise, return False.
    return False
`

print(is_palindrome("Never Odd or Even")) # Should be True
print(is_palindrome("abc")) # Should be False
print(is_palindrome("kayak")) # Should be True

![image](https://github.com/ManJ-PC/Business-Analytics-Journey/assets/7607213/b0b053d9-dce4-4f61-90ae-0692e2a4d37e)



![image](https://github.com/ManJ-PC/Business-Analytics-Journey/assets/7607213/07bc6c68-f256-4c17-a091-6f74975abddb)
![image](https://github.com/ManJ-PC/Business-Analytics-Journey/assets/7607213/1e713b58-1072-4a6e-aae6-468f34bbb29b)


3 - ![image](https://github.com/ManJ-PC/Business-Analytics-Journey/assets/7607213/f5025774-680e-46e4-8575-e2459a105908)


2 - ![image](https://github.com/ManJ-PC/Business-Analytics-Journey/assets/7607213/0a93467c-0336-41f0-9b27-d47227d5702f)

1 - ![image](https://github.com/ManJ-PC/Business-Analytics-Journey/assets/7607213/04ebde3b-ab8c-4bd8-9cc1-4c022b1f1265)

for i in range(2,-200, -12):

     print(i)
2

-10

-22

-34

-46

-58

-70

-82

-94

-106

-118

-130

-142

-154

-166

-178

-190

![image](https://github.com/ManJ-PC/Business-Analytics-Journey/assets/7607213/59b3ae6b-38d4-4035-bbcf-e423013b02d0)

![image](https://github.com/ManJ-PC/Business-Analytics-Journey/assets/7607213/160a9175-85b0-43b1-bcce-c2e81817bc26)






























































































































































