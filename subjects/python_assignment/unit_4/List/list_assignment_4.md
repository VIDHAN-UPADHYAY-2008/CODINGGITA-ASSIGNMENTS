Q1. Richest Customer Wealth

accounts = [[1, 2, 3], [3, 2, 1]]

maximum = 0

for i in range(len(accounts)):
    total = 0

    for j in range(len(accounts[i])):
        total = total + accounts[i][j]

    if total > maximum:
        maximum = total

print(maximum)


Q2. Count Matching Pairs

nums = [1, 2, 3, 1, 1, 3]

count = 0

for i in range(len(nums)):
    for j in range(i + 1, len(nums)):
        if nums[i] == nums[j]:
            count = count + 1

print(count)


Q3. Contains Duplicate

nums = [1, 2, 3, 1]

found = False

for i in range(len(nums)):
    for j in range(i + 1, len(nums)):
        if nums[i] == nums[j]:
            found = True

if found == True:
    print(True)
else:
    print(False)


Q4. Maximum Number of Words Found in Sentences

sentences = [
    "alice and bob love practice",
    "i think so too",
    "this is great thanks very much"
]

maximum = 0

for i in range(len(sentences)):
    words = sentences[i].split()
    count = len(words)

    if count > maximum:
        maximum = count

print(maximum)


Q5. Find the Largest Sum of Neighbouring Numbers

nums = [-2, 1, -3, 4, -1, 2, 1, -5, 4]

maximum = nums[0]

for i in range(len(nums)):
    total = 0

    for j in range(i, len(nums)):
        total = total + nums[j]

        if total > maximum:
            maximum = total

print(maximum)


Q6. Create a New List Using Index Values

nums = [0, 2, 1, 5, 3, 4]

ans = []

for i in range(len(nums)):
    position = nums[i]
    value = nums[position]
    ans.append(value)

print(ans)


Q7. Concatenation of Array

nums = [1, 2, 1]

ans = []

for i in range(len(nums)):
    ans.append(nums[i])

for i in range(len(nums)):
    ans.append(nums[i])

print(ans)


Q8. Running Sum of 1D Array

nums = [1, 2, 3, 4]

ans = []
total = 0

for i in range(len(nums)):
    total = total + nums[i]
    ans.append(total)

print(ans)


Q9. Move Zeroes

nums = [0, 1, 0, 3, 12]

ans = []
zero_count = 0

for i in range(len(nums)):
    if nums[i] != 0:
        ans.append(nums[i])
    else:
        zero_count = zero_count + 1

for i in range(zero_count):
    ans.append(0)

print(ans)


Q10. Remove Element

nums = [3, 2, 2, 3]
val = 3

ans = []

for i in range(len(nums)):
    if nums[i] != val:
        ans.append(nums[i])

print(ans)


Q11. Shuffle the Array

nums = [2, 5, 1, 3, 4, 7]
n = 3

ans = []

for i in range(n):
    ans.append(nums[i])
    ans.append(nums[i + n])

print(ans)


Q12. Kids With the Greatest Number of Candies

candies = [2, 3, 5, 1, 3]
extraCandies = 3

maximum = candies[0]

for i in range(len(candies)):
    if candies[i] > maximum:
        maximum = candies[i]

ans = []

for i in range(len(candies)):
    total = candies[i] + extraCandies

    if total >= maximum:
        ans.append(True)
    else:
        ans.append(False)

print(ans)


Q13. Count Smaller Numbers

nums = [8, 1, 2, 2, 3]

ans = []

for i in range(len(nums)):
    count = 0

    for j in range(len(nums)):
        if nums[j] < nums[i]:
            count = count + 1

    ans.append(count)

print(ans)


Q14. Find Numbers with Even Number of Digits

nums = [12, 345, 2, 6, 7896]

count = 0

for i in range(len(nums)):
    digits = str(nums[i])
    total = len(digits)

    if total % 2 == 0:
        count = count + 1

print(count)


Q15. Plus One

digits = [1, 2, 3]

i = len(digits) - 1

while i >= 0:
    if digits[i] < 9:
        digits[i] = digits[i] + 1
        break
    else:
        digits[i] = 0

    i = i - 1

if i < 0:
    digits.insert(0, 1)

print(digits)


Q16. Remove Duplicates from Sorted Array

nums = [1, 1, 2]

ans = []

for i in range(len(nums)):
    if i == 0:
        ans.append(nums[i])
    else:
        if nums[i] != nums[i - 1]:
            ans.append(nums[i])

print(ans)


Q17. Merge Sorted Array

nums1 = [1, 2, 3, 0, 0, 0]
m = 3

nums2 = [2, 5, 6]
n = 3

ans = []

for i in range(m):
    ans.append(nums1[i])

for i in range(n):
    ans.append(nums2[i])

ans.sort()

print(ans)


Q18. Make Pairs and Get the Largest Total

nums = [1, 4, 3, 2]

nums.sort()

total = 0

for i in range(0, len(nums), 2):
    total = total + nums[i]

print(total)


Q19. Two Sum

nums = [2, 7, 11, 15]
target = 9

for i in range(len(nums)):
    for j in range(i + 1, len(nums)):
        if nums[i] + nums[j] == target:
            print([i, j])


Q20. Find the Balance Position

nums = [1, 7, 3, 6, 5, 6]

found = False

for i in range(len(nums)):
    left_sum = 0
    right_sum = 0

    for j in range(i):
        left_sum = left_sum + nums[j]

    for j in range(i + 1, len(nums)):
        right_sum = right_sum + nums[j]

    if left_sum == right_sum:
        print(i)
        found = True
        break

if found == False:
    print(-1)
