# Regex in Python: Filter Words Without the Letter 'e'

## 🎯 Aim
To write a Python program that filters out and returns all elements from a list **that do not contain the letter `'e'`**, using **regular expressions (regex)**.

## 🧠 Algorithm
1. Import the `re` module.
2. Initialize an empty list `l1` to store results.
3. Define a list of words:  
   `items = ['goal', 'new', 'user', 'sit', 'eat', 'dinner']`
4. Iterate through each word in the list:
   - Use `re.search(r"e", i)` to check if the word contains `'e'`.
   - If **not**, append the word to `l1`.
5. Print the final filtered list.

## 🧾 Program
<img width="947" height="505" alt="image" src="https://github.com/user-attachments/assets/4b47002b-deb3-4272-b206-af314a4d88aa" />

## Output
<img width="637" height="51" alt="image" src="https://github.com/user-attachments/assets/31e6b235-4ae7-4396-947a-6ee37ac8fa35" />

## Result
Thus,the  Python program that filters out and returns all elements from a list **that do not contain the letter `'e'`**, using regular expressions was executed successfully
