# OverTheWire: Bandit

## Overview
Bandit is a classic beginner wargame designed to teach Linux command-line fundamentals through a series of levels — each level requires finding a password hidden somewhere on the system (in a file, inside an encoded string, hidden by permissions, etc.) in order to SSH into the next level. I used it as a free supplement to reinforce Linux fundamentals alongside TryHackMe.

## Tools & Skills Used
- **SSH** — connecting into each level of the game as a new low-privilege user.
- **Core Linux commands** — `ls`, `cat`, `find`, `grep`, file permission commands, and basic scripting/piping (`|`) to chain commands together and filter output.
- **Encoding/decoding basics** — some levels required recognizing and decoding data (e.g., base64) to reveal the next password.
- **File system exploration** — searching through directories, hidden files, and unusual file types to locate hidden information.

## What I Did
Worked through progressive levels, each one adding a small new Linux/CLI skill on top of the last — from simple file reading to combining commands with pipes and filtering output to isolate exactly the piece of information needed.

## Key Takeaway
Bandit is a great low-stakes way to build real command-line speed and confidence outside of a "guided" lab environment — every level forces you to actually think and search instead of following a script, which is much closer to the trial-and-error problem-solving real pentesting requires.
