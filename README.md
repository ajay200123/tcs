# 🧩 TCS NQT Preparation Guide (2026)

---

# 🧩 PART A: FOUNDATION SECTION (75 MIN)

---

# 🧠 1. VERBAL ABILITY (24 Questions)

## 🔹 Q1–Q5: Synonyms & Antonyms

Q1. Synonym of “Rapid”  
A) Slow  
B) Fast ✔  
C) Weak  
D) Late  

Q2. Antonym of “Ancient”  
A) Old  
B) Modern ✔  
C) Historic  
D) Past  

Q3. Synonym of “Difficult”  
A) Easy  
B) Hard ✔  
C) Soft  
D) Simple  

Q4. Antonym of “Increase”  
A) Grow  
B) Decrease ✔  
C) Rise  
D) Add  

Q5. Synonym of “Happy”  
A) Sad  
B) Joyful ✔  
C) Angry  
D) Tired  

---

## 🔹 Q6–Q10: Grammar

Q6. He ___ going to school → is  
Q7. They ___ playing football → are  
Q8. She ___ completed her work → has  
Q9. I ___ a student → am  
Q10. He ___ not know the answer → does  

---

## 🔹 Q11–Q15: General Knowledge

Q11. Opposite of Hot → Cold  
Q12. Capital of India → Delhi  
Q13. Largest planet → Jupiter  
Q14. 2 + 2 = 4  
Q15. Water formula → H₂O  

---

## 🔹 Q16–Q24: Sentence Fillers

Q16. She ___ very intelligent → is  
Q17. Birds ___ in the sky → fly  
Q18. I ___ hungry → am  
Q19. They ___ football yesterday → played  
Q20. He ___ to office daily → goes  
Q21. She ___ a book now → is reading  
Q22. We ___ happy → are  
Q23. He ___ not come yesterday → did not  
Q24. I ___ finished my work → have  

---

# 🧠 VERBAL SUMMARY

✔ Grammar-heavy  
✔ Easy scoring  
✔ Direct questions  

---

# 🧠 2. REASONING ABILITY (30 Questions)

---

## 🔹 Number Series

Q25. 2, 4, 8, 16 → 32  
Q26. 3, 6, 9, 12 → 15  
Q27. 5, 10, 20, 40 → 80  
Q28. 1, 4, 9, 16 → 25  
Q29. 10, 20, 30 → 40  
Q30. 7, 14, 28 → 56  

---

## 🔹 Coding-Decoding

Q31. CAT → DBU, DOG → EPH  
Q32. ABC → BCD, XYZ → YZA  
Q33. HELLO → IFMMP, WORLD → XPSME  
Q34. BAT → CBU, MAN → NBO  

---

## 🔹 Direction Sense

Q36. East + North → North-East  
Q37. West + South → South-West  
Q38. North + East → North-East  
Q39. South + West → South-West  
Q40. Straight → Same direction  

---

# 🧠 REASONING SUMMARY

✔ Pattern recognition is key  
✔ Coding-decoding + series dominate  

---

# 🔢 3. NUMERICAL ABILITY (26 Questions)

---

## 🔹 Percentage

Q56. 20% of 200 = 40  
Q57. 10% of 500 = 50  
Q58. 25% of 80 = 20  
Q59. 50% of 90 = 45  
Q60. 5% of 1000 = 50  

---

## 🔹 Average

Q61. Avg(2,4,6) = 4  
Q62. Avg(10,20) = 15  
Q63. Avg(3,6,9) = 6  
Q64. Avg(8,8,8) = 8  

---

## 🔹 Time & Work

Q66. 60 km/h × 2h = 120 km  
Q67. 100 km / 2h = 50 km/h  
Q68. Work doubles → time halves  

---

# 🔢 NUMERICAL SUMMARY

✔ Formula-based  
✔ High scoring  

---

# 💻 4. PROGRAMMING LOGIC (10 Questions)

Q82. `print(2*3+4)` → 10  

Q83:
```python
for i in range(3):
    print(i)
```
Output:
0 1 2

Q84. Even check → n % 2 == 0
Q85. Reverse string → s[::-1]
Q86. Max → max(arr)

# 💻 PART B: ADVANCED SECTION

---

# 🧠 5. ADVANCED REASONING

✔ Profit & Loss  
✔ Ratio problems  
✔ Tables & charts  
✔ Logical puzzles  

---

# 💻 6. CODING QUESTIONS

## Fibonacci Series
```python
    n = int(input())
    a, b = 0, 1

    for i in range(n):
        print(a, end=" ")
        a, b = b, a + b
```
---

## Second Largest
```python
    arr = list(map(int, input().split()))
    arr = list(set(arr))
    arr.sort()
    print(arr[-2])
```
---

## Count >= 50
```python
    n = int(input())
    arr = list(map(int, input().split()))

    count = 0
    for x in arr:
        if x >= 50:
            count += 1

    print(count)
```
---

## XOR Unique
```python
    arr = list(map(int, input().split()))
    res = 0

    for i in arr:
        res ^= i

    print(res)
```
---

## Missing Number
```python
    arr = list(map(int, input().split()))
    n = len(arr) + 1

    print(n * (n + 1) // 2 - sum(arr))
```
---

## Even Sum
```python
    arr = list(map(int, input().split()))
    print(sum(x for x in arr if x % 2 == 0))
```
---

# 📊 CORE PATTERNS (TCS IMPORTANT)

| Pattern     | Meaning         |
|------------|-----------------|
| Array      | Group data      |
| String     | Text data       |
| XOR        | Unique element  |
| Fibonacci  | Step dependency |
| Prefix Sum | Range queries   |

---

# 🚀 FINAL INSIGHT

✔ Arrays → 40%  
✔ Strings → 25%  
✔ XOR → 10%  
✔ Fibonacci → 15%  
✔ Prefix Sum → 10%
