# OverTheWire CTF Notes

## What is a CTF?
CTF means Capture The Flag. It is a security challenge format where you solve small tasks to find a hidden flag, password, or proof of completion. CTFs are used to practice Linux, networking, cryptography, reverse engineering, web basics, and problem-solving.

## What is OverTheWire?
OverTheWire is a collection of wargames and security exercises. The Bandit wargame is the best starting point because it teaches command-line basics and simple Linux security concepts step by step.

## What this gives you
This practice series helps you learn how to:

- use the Linux terminal confidently
- inspect files and directories
- work with hidden files, special filenames, and file permissions
- search content inside files
- decode and transform data
- connect to remote services over SSH and SSL/TLS
- think like a security problem solver

## What I learned from Bandit levels 0 to 17

### Level 0 to 1
Learned how to connect by SSH and use `pwd`, `ls`, and `cat` to find a password stored in a file.

### Level 1 to 2
Learned how to read a file whose name is a single dash, which needs special handling.

### Level 2 to 3
Learned how to read a file whose name contains spaces by escaping the spaces or quoting the filename.

### Level 3 to 4
Learned how to reveal hidden files with `ls -la` and inspect them inside a directory.

### Level 4 to 5
Learned how to identify the only human-readable file among many files.

### Level 5 to 6
Learned how to search recursively with `find` using file size, type, and executability conditions.

### Level 6 to 7
Learned how to search the whole system for a file owned by a specific user and group, while hiding permission errors.

### Level 7 to 8
Learned how to use `strings` and `grep` to extract a target word from a large text file.

### Level 8 to 9
Learned how to combine `sort` and `uniq` to find a line that appears only once.

### Level 9 to 10
Learned how to use `strings` to find readable text inside a mostly binary file.

### Level 10 to 11
Learned how to decode Base64 data with `base64 -d`.

### Level 11 to 12
Learned how to reverse a ROT13-style substitution with `tr`.

### Level 12 to 13
Learned how to work with a hexdump, then repeatedly unpack compressed data in a temporary directory.

### Level 13 to 14
Learned how to use a private SSH key to log into the next level and how file permissions matter.

### Level 14 to 15
Learned how to send a password to a local service on a specific port.

### Level 15 to 16
Learned how to use SSL/TLS when talking to a local service on a port.

### Level 16 to 17
Learned how to scan a port range, detect which ports speak SSL/TLS, and retrieve a private key from the correct service.

### Level 17 to 18
Learned how to compare two files and find the line that changed between them.

## Summary
Bandit teaches the fundamentals of Linux and security one small step at a time. The main skills are file navigation, pattern matching, text processing, encoding/decoding, permissions, SSH, and basic network interaction. These are the core habits needed before moving on to harder CTFs.
