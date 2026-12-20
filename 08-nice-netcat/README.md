# 08 - Nice netcat

## Challenge Information

- **Platform:** CyLab Security Academy
- **Category:** General Skills
- **Status:** Solved
- **Date Completed:** December 20, 2026

## Objective

Connect to a remote server using Netcat and decode decimal ASCII values to retrieve the flag.

## Tools Used

- Linux Terminal
- Netcat (nc)
- Python 3

## Methodology

### Step 1: Establish a Remote Connection

I established a connection to the remote server using Netcat.

```bash
nc chatelaine.cylabacademy.net 13224
```

The server returned a sequence of decimal ASCII values.

### Step 2: Store the ASCII Values

I opened the Python interpreter and assigned the numerical values to a list.

```python
numbers = [97, 99, 97, 100, 101]
```

Note: The list above is a shortened example to avoid revealing the complete flag.

### Step 3: Decode the ASCII Values

I created a for loop to iterate through the list and convert each integer into its corresponding character using Python's built-in chr() function.

```python
for number in numbers:
    print(chr(number), end="")
```

The end="" argument prevented Python from inserting a newline after each character, allowing the decoded flag to appear as one continuous string.

### Step 4: Submit the Flag

I submitted the decoded flag and successfully completed the challenge.

## Knowledge Gained

- Establishing remote connections using Netcat.
- Understanding decimal ASCII and Unicode code points.
- Creating and manipulating Python lists.
- Iterating through lists using for loops.
- Using nested Python functions.
- Controlling output with the end argument.
- Understanding the relationship between chr() and ord().

## Personal Reflection

This challenge allowed me to apply programming concepts I have been learning while developing Sweets, my local AI assistant.

Rather than relying on an online ASCII converter, I used Python to perform the conversion myself. This strengthened my understanding of how programming can be applied to cybersecurity, data decoding, and automation.

## Result

Challenge successfully completed.

The flag has been intentionally omitted to preserve the challenge for other learners.
