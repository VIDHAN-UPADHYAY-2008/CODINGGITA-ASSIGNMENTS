Q1. Membership in a String
text = "python"
print("p" in text)
print("P" in text)
print("tho" in text)
print("java" in text)

Q2. Membership in a List
numbers = [10, 20, 30, 40, 50]
print(10 in numbers)
print(25 in numbers)
print(50 in numbers)
print(10 not in numbers)

Q3. String Concatenation
a = "Good"
b = "Morning"
print(a + b)
print(a + " " + b)

Q4. List Concatenation
first = [1, 2]
second = [3, 4]
result = first + second
print(result)
print(first)
print(second)

Q5. Append Elements One by One
numbers = []
numbers.append(10)
numbers.append(20)
numbers.append(30)
print(numbers)
print(len(numbers))

Q6. Append Different Data Types
details = []
details.append("Aarav")
details.append(18)
details.append(True)
details.append(75.5)
print(details)
print(type(details[1]))
print(type(details[2]))

Q7. Assigning One Integer Variable to Another
a = 10
b = a
b += 1
print(a)
print(b)

Q8. Two Variables Referencing the Same List
first = [1, 2, 3]
second = first
second += [4]
print(first)
print(second)
print(first is second)

Q9. Changing a Shared List Using append()
first = [5, 10, 15]
second = first
second.append(20)
print(first)
print(second)
print(id(first) == id(second))

Q10. Creating a Shallow Copy Using copy()
first = [1, 2, 3]
second = first.copy()
second.append(4)
print(first)
print(second)
print(first is second)
print(first == second)

Q11. Copying a List and Comparing Object IDs
first = ["red", "green", "blue"]
second = first.copy()
print(first == second)
print(first is second)
print(id(first) == id(second))

Q12. Insert at Different Positions
numbers = [10, 30, 40]
numbers.insert(1, 20)
numbers.insert(0, 5)
print(numbers)

Q13. Insert Using an Index Beyond the List Length
numbers = [0, 1]
numbers.insert(5, 2)
print(numbers)
print(numbers[2])

Q14. Extend a List with Another List
first = [1, 2]
second = [3, 4]
first.extend(second)
print(first)
print(second)

Q15. Extend with a Nested List
numbers = []
numbers.extend([1, 2])
numbers.extend([[3, 4]])
print(numbers)
print(len(numbers))
print(numbers[2])

Q16. pop() Without an Index
numbers = [10, 20, 30, 40]
removed = numbers.pop()
print(numbers)
print(removed)

Q17. pop() with an Index
numbers = [10, 20, 30, 40, 50]
removed = numbers.pop(1)
print(numbers)
print(removed)

Q18. remove() Deletes the First Matching Value
numbers = [1, 2, 2, 3, 2, 4]
numbers.remove(2)
print(numbers)
print(numbers.count(2))

Q19. Delete an Element Using del
numbers = [10, 20, 30, 40, 50]
del numbers[1]
print(numbers)

Q20. Delete a Slice Using del
numbers = [10, 20, 30, 40, 50, 60]
del numbers[1:4]
print(numbers)

Q21. Clear All Elements
numbers = [1, 2, 3, 4]
numbers.clear()
print(numbers)
print(len(numbers))

Q22. Find an Element's Index
numbers = [10, 20, 30, 20, 40]
print(numbers.index(20))
print(numbers.index(40))

Q23. Count Repeated Elements
numbers = [1, 2, 3, 3, 3, 4, 4, 5]
print(numbers.count(3))
print(numbers.count(4))
print(numbers.count(7))

Q24. Sort Numbers and Strings
numbers = [20, 10, 5, 10, 13, 34]
numbers.sort()
print(numbers)
words = ["ball", "apple", "cat"]
words.sort()
print(words)

Q25. Difference Between sort() and reverse()
first = [5, 2, 8, 1]
first.sort()
print(first)
first.reverse()
print(first)
second = [5, 2, 8, 1]
second.reverse()
print(second)

Q26. Search for a Character in a String
word = input("Enter a word: ")
character = input("Enter a character: ")
if character in word:
    print(character + " is present in " + word + ".")
else:
    print(character + " is not present in " + word + ".")

Q27. Check Whether a Number Exists in a List
numbers = [12, 25, 38, 45, 50, 63]
num = int(input("Enter a number: "))
if num in numbers:
    print(num, "is present in the list.")
else:
    print(num, "is not present in the list.")

Q28. Join Two Strings
first = input("Enter first name: ")
last = input("Enter last name: ")
full_name = first + " " + last
print("Full name:", full_name)

Q29. Combine Two Lists
first = [10, 20, 30]
second = [40, 50, 60]
combined = first + second
print("First list:", first)
print("Second list:", second)
print("Combined list:", combined)

Q30. Create a List of Numbers
numbers = []
n = int(input("How many numbers do you want to enter? "))
i = 1
while i <= n:
    num = int(input("Enter " + str(i) + "-number: "))
    numbers.append(num)
    i += 1
print("Final list:", numbers)
print("Total elements:", len(numbers))

Q31. Create a List of Student Names
names = []
n = int(input("How many students? "))
i = 1
while i <= n:
    name = input("Enter student " + str(i) + " name: ")
    names.append(name)
    i += 1
print("Student names:", names)

Q32. Create a List of Even Numbers
numbers = []
even = []
n = int(input("How many numbers? "))
i = 1
while i <= n:
    num = int(input("Enter number " + str(i) + ": "))
    numbers.append(num)
    i += 1
for num in numbers:
    if num % 2 == 0:
        even.append(num)
print("Original list:", numbers)
print("Even numbers:", even)

Q33. Observe Changes Through Two References
first = [10, 20, 30]
second = first
second.append(40)
print("First list:", first)
print("Second list:", second)
print("Same object:", first is second)

Q34. Create an Independent Copy
original = [2, 4, 6, 8]
copied = original.copy()
copied.append(10)
print("Original list:", original)
print("Copied list:", copied)
print("Same object:", id(original) == id(copied))

Q35. Observe Shallow Copy with a Nested List
original = [[1, 2], [3, 4]]
copied = original.copy()
copied[0].append(5)
copied[1] = [7, 8]
print("Original:", original)
print("Copied:", copied)

Q36. Insert an Element at a Given Position
numbers = [10, 20, 40, 50]
num = int(input("Enter a number: "))
index = int(input("Enter an index: "))
numbers.insert(index, num)
print("Updated list:", numbers)

Q37. Insert an Element at the Beginning
names = ["Riya", "Aman", "Karan"]
name = input("Enter a name: ")
names.insert(0, name)
print("Updated names:", names)

Q38. Extend One List with Another
morning_batch = ["Aarav", "Riya", "Kabir"]
evening_batch = ["Meera", "Dev"]
morning_batch.extend(evening_batch)
print("Morning batch:", morning_batch)
print("Evening batch:", evening_batch)

Q39. Extend a List with Multiple Values
numbers = []
numbers.extend([10, 20])
numbers.extend([30, 40, 50])
print("Final list:", numbers)
print("Length:", len(numbers))

Q40. Remove the Last Element Using pop()
numbers = [10, 20, 30, 40, 50]
removed = numbers.pop()
print("Updated list:", numbers)
print("Removed value:", removed)

Q41. Remove an Element at a Given Index
numbers = [5, 10, 15, 20, 25, 30]
index = int(input("Enter index to remove: "))
removed = numbers.pop(index)
print("Removed value:", removed)
print("Updated list:", numbers)

Q42. Remove a Particular Value
numbers = [10, 20, 30, 20, 40, 20]
num = int(input("Enter value to remove: "))
numbers.remove(num)
print("Updated list:", numbers)

Q43. Delete an Element and a Slice
numbers = [10, 20, 30, 40, 50, 60, 70]
del numbers[1]
del numbers[2:4]
print("Final list:", numbers)

Q44. Clear a List
subjects = ["Python", "Maths", "English", "Physics"]
subjects.clear()
print("Subjects:", subjects)
print("Length:", len(subjects))

Q45. Find the First Position of a Value
numbers = [12, 25, 18, 25, 30, 25]
num = int(input("Enter number to search: "))
index = numbers.index(num)
print("First occurrence index:", index)

Q46. Count Occurrences of a Number
numbers = [2, 4, 2, 6, 2, 8, 4, 10]
num = int(input("Enter number: "))
count = numbers.count(num)
print(num, "occurs", count, "times.")

Q47. Sort Numbers in Ascending and Descending Order
numbers = [45, 12, 78, 23, 9, 56]
numbers.sort()
print("Ascending order:", numbers)
numbers.sort(reverse=True)
print("Descending order:", numbers)

Q48. Sort Student Names Alphabetically
names = ["Rohan", "Aman", "Meera", "Karan", "Asha"]
names.sort()
print("Sorted names:", names)

Q49. Reverse a List Without Sorting
numbers = [10, 30, 20, 50, 40]
print("Before reverse:", numbers)
numbers.reverse()
print("After reverse:", numbers)

Q50. Work with a 3 × 3 Matrix
matrix = [
    [1, 2, 3],
    [4, 5, 6],
    [7, 8, 9]
]
print("First element:", matrix[0][0])
matrix[0][0] = 10
print("Updated matrix:", matrix)
print("Matrix elements:")
for row in matrix:
    for element in row:
        print(element)
