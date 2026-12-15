Q1. First and Last Item

n = int(input())
numbers = list(map(int, input().split()))

print("First:", numbers[0])
print("Last:", numbers[-1])


Q2. Find an Item by Position

n = int(input())
colors = input().split()
position = int(input())

print(colors[position])


Q3. Access from the End

n = int(input())
foods = input().split()

print(foods[-2])


Q4. Update a List Item

n = int(input())
scores = list(map(int, input().split()))
position = int(input())
new_score = int(input())

scores[position] = new_score

print(scores)


Q5. Get the First Three Items

n = int(input())
numbers = list(map(int, input().split()))

print(numbers[:3])


Q6. Get Items from the Middle to the End

n = int(input())
letters = input().split()

print(letters[2:])


Q7. Pick Every Second Number

n = int(input())
numbers = list(map(int, input().split()))

print(numbers[::2])


Q8. Reverse a List with Slicing

n = int(input())
letters = input().split()

print(letters[::-1])


Q9. Add a New Item

n = int(input())
numbers = list(map(int, input().split()))
new_number = int(input())

numbers.append(new_number)

print(numbers)


Q10. Add Several Items

n = int(input())
first = list(map(int, input().split()))

m = int(input())
second = list(map(int, input().split()))

first.extend(second)

print(first)


Q11. Count a Value

n = int(input())
numbers = list(map(int, input().split()))
target = int(input())

print(numbers.count(target))


Q12. Sort Numbers

n = int(input())
numbers = list(map(int, input().split()))

numbers.sort()

print(numbers)


Q13. Read a Nested List

rows, columns = map(int, input().split())

matrix = []

for i in range(rows):
    numbers = list(map(int, input().split()))
    matrix.append(numbers)

print(matrix[1][0])


Q14. Sum Each Matrix Row

rows, columns = map(int, input().split())

matrix = []

for i in range(rows):
    numbers = list(map(int, input().split()))
    matrix.append(numbers)

for i in range(rows):
    total = 0
    for j in range(columns):
        total = total + matrix[i][j]
    print(total)


Q15. Add Two Matrices

rows, columns = map(int, input().split())

first = []
second = []
result = []

for i in range(rows):
    numbers = list(map(int, input().split()))
    first.append(numbers)

for i in range(rows):
    numbers = list(map(int, input().split()))
    second.append(numbers)

for i in range(rows):
    row = []
    for j in range(columns):
        total = first[i][j] + second[i][j]
        row.append(total)
    result.append(row)

for i in range(rows):
    for j in range(columns):
        print(result[i][j], end=" ")
    print()
