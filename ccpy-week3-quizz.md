3 - ![image](https://github.com/ManJ-PC/Business-Analytics-Journey/assets/7607213/f5025774-680e-46e4-8575-e2459a105908)

```python
def is_power_of(number, base):
    # Base case: when number is smaller than base.
    if number < base:
        # If number is equal to 1, it's a power (base**0).
        return number == 1

    # Recursive case: keep dividing number by base.
    return is_power_of(number / base, base)

print(is_power_of(8, 2))   # Should be True
print(is_power_of(64, 4))  # Should be True
print(is_power_of(70, 10)) # Should be False ```


```python 
def is_power_of(number, base):
  # Base case: when number is smaller than base.
  if number < base:
    # If number is equal to 1, it's a power (base**0).
    return number == 1

  # Recursive case: keep dividing number by base.
  return is_power_of(number/base, base)

print(is_power_of(8,2)) # Should be True
print(is_power_of(64,4)) # Should be True
print(is_power_of(70,10)) # Should be False ```



```{ def count_users(group):
  count = 0
  for member in get_members(group):
    count += 1
    if is_group(member):
      count += count_users(member)-1
  return count

print(count_users("sales")) # Should be 3
print(count_users("engineering")) # Should be 8
print(count_users("everyone")) # Should be 18 }```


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

