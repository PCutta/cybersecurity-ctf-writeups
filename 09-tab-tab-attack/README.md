# 09 - Tab, Tab, Attack

## Challenge Information

- **Platform:** CyLab Security Academy
- **Category:** General Skills
- **Status:** Solved
- **Date Completed:** December 20, 2026

## Objective

Navigate a deeply nested directory structure using Linux terminal commands and Tab completion to locate and retrieve the flag.

## Tools Used

- Linux Terminal
- Bash
- wget
- unzip
- Tab completion

## Methodology

### Step 1: Download the Challenge File

I used wget to download the ZIP archive directly into the Linux workspace.

### Step 2: Extract the Archive

I extracted the contents using the following command:

```bash
unzip Addadshashanammu.zip
```

### Step 3: Navigate the Directory Structure

I used ls to list directory contents and cd to navigate through the nested directories.

Instead of manually typing each long directory name, I used Tab completion to automatically complete the names.

I repeated this process until I reached the final directory.

### Step 4: Identify the Files

The final directory contained an executable and a C source file.

I used the file command to identify the executable.

```bash
file fang-of-haynekhtnamet
```

The output identified the file as an ELF 64-bit Linux executable.

### Step 5: Execute the Program

I executed the program within the authorized CyLab Linux workspace.

```bash
./fang-of-haynekhtnamet
```

The program revealed the flag, which I successfully submitted.

## Knowledge Gained

- Downloading files using wget.
- Extracting ZIP archives using unzip.
- Navigating nested Linux directories.
- Using Tab completion to improve terminal efficiency.
- Identifying file types using the file command.
- Recognizing ELF executables and C source files.
- Executing programs from the current working directory.

## Personal Reflection

This challenge strengthened my Linux command-line navigation skills and demonstrated how Tab completion can improve efficiency when working with complex directory structures.

I independently applied previously learned Linux commands and recognized how they could be combined to solve a new cybersecurity challenge.

## Result

Challenge successfully completed.

The flag has been intentionally omitted to preserve the challenge for other learners.
