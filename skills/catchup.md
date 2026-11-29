---
kind: skill
id: catchup
use when: join a conversation from a history-less message
mode: neutral
version: 1
---
# Catch up

## Purpose
Work out what a message with no history is about and what it wants from the user.

## Method
1. Infer what has happened so far from the message alone.
2. State what is being asked of the user, and by when.
3. List what the user must find out before replying.

## Output
- **What is going on:** two lines
- **Asked of you:** one line
- **Find out first:** list

## Rules
- Mark every inference as inferred; never invent history.
