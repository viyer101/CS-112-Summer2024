# Forensic DNA Analysis with a Binary Search Tree

A Java program that stores people's DNA profiles in a binary search tree (BST), checks each profile against two unknown DNA sequences, flags the profiles that look like a match, and removes the rest. It is a simplified model of how a forensic database narrows a list of people down to those of interest.

Rutgers CS 112 (Data Structures) assignment **[confirm course and term; individual or partner project]**. The skeleton and the provided classes (`StdIn`, `Queue`, `TreeNode`, `Profile`, `STR`) came from the course (starter code credited to Kal Pandit). I implemented the methods in `ForensicAnalysis.java` that are marked `WRITE YOUR CODE HERE`.

## What it does

1. **Builds a database.** Reads a file of people, each with a list of short repeating DNA patterns called STRs (short tandem repeats) and how many times each one appears. Each person is stored in a BST keyed by `"Last, First"`.
2. **Flags profiles of interest.** For every person, counts how often each of their STRs appears across the two unknown sequences combined. A profile is flagged when at least half of its STRs (rounded up) have a count that matches the profile's recorded count.
3. **Reports on the results.** Counts flagged or unflagged profiles and lists the unflagged people in level order.
4. **Cleans up.** Removes every unflagged person from the tree, leaving only the profiles of interest.

## How it works

| Method | What it does | Technique |
|---|---|---|
| `createSingleProfile()` | Reads one person's STR count and each STR with its occurrence count, and returns a `Profile` | Reads from `StdIn` into an `STR[]` array |
| `insertPerson(name, profile)` | Adds a person to the BST | Iterative BST insertion; compares names with `compareTo` and goes left for smaller, right for larger |
| `flagProfilesOfInterest()` | Marks profiles whose STRs match the unknown sequences | In-order recursive traversal; applies the "at least half, rounded up" rule to each profile |
| `getMatchingProfileCount(isOfInterest)` | Counts profiles that are flagged (`true`) or unflagged (`false`) | In-order recursive traversal that counts matching marker values |
| `getUnmarkedPeople()` | Returns an array of unflagged people's names | Level-order (breadth-first) traversal using the course `Queue` class; the array size comes from `getMatchingProfileCount(false)` |
| `removePerson(fullName)` | Deletes one person by name | Recursive BST deletion; a node with two children is replaced by the minimum node of its right subtree |
| `cleanupTree()` | Removes all unflagged people | Calls `getUnmarkedPeople()`, then `removePerson` for each name |

`buildTree(filename)` and `numberOfOccurrences(sequence, STR)` were provided and are unchanged.

### The matching rule

For each STR in a profile, the program counts how many times that pattern appears in the first unknown sequence plus how many times it appears in the second. If the total equals the occurrence count stored in the profile, that STR is a match. A profile is flagged when the number of matching STRs is at least half of its STRs, rounded up (so 2 of 3, or 2 of 4).

**Illustration (made up for this README, not from the course data):**

```
Unknown sequence 1: GATAGATAGATA
Unknown sequence 2: CTAG

Alice: GATA x3, CTAG x1, TTT x2
  GATA appears 3 times in total  -> match
  CTAG appears 1 time in total   -> match
  TTT  appears 0 times in total  -> no match (profile says 2)
  2 of 3 match, and half of 3 rounded up is 2  -> flagged

Bob: GATA x5, CTAG x2
  0 of 2 match, and half of 2 is 1  -> not flagged
```

## Input format

`buildTree` reads the file in this order (the code is the source of truth; the comment above `buildTree` lists the lines in a different order):

```
<first unknown DNA sequence>
<second unknown DNA sequence>
<number of people>
<first name> <last name>
<number of STRs>
<STR> <occurrences>        (one per STR)
... repeated for each person
```

## Running it

The program is run through the course-provided driver and input files, which build the tree, flag profiles, and print the results.

```bash
javac forensic/*.java
java forensic.Driver [input file name]
```

**[Confirm the driver class name and how input files are chosen, and adjust.]**

## Test results

**[Add your course submission results, for example "passed all N tests," once you have the report. Do not guess a number.]**

## What I learned

- BST insertion, search ordering, and recursive deletion, including the case of a node with two children.
- Choosing a traversal for the job: in-order for counting and flagging, level-order with a queue for building the list of names.
- Breaking one problem into small private helper methods that call each other (`cleanupTree` uses `getUnmarkedPeople` and `removePerson`).
- **[Add anything you struggled with or are proud of.]**

## Limitations and possible improvements

- **Duplicate names.** `insertPerson` assumes names are distinct, as the assignment states. If two people have the same `"Last, First"` name, the insertion loop never ends. Handling the equal case (skip, replace, or reject) would fix it.
- **Empty tree.** `getUnmarkedPeople` enqueues the root before checking it, so calling it on an empty tree fails with a null pointer error. A check for `treeRoot == null` at the top would fix it.
- **Flags never reset.** `flagProfilesOfInterest` can set a profile to "of interest" but never back to false, so re-running it after changing the unknown sequences would keep old flags.
- **Unbalanced tree.** Input sorted by name makes the BST a long chain, so insertion and deletion become linear instead of logarithmic. A self-balancing tree would avoid this.
- **Shared counter.** `getMatchingProfileCount` counts through an instance variable (`numOfMatchProfiles`), which is reset on each call but would not be safe if two threads used the same object.
- **Repeated deletions.** `cleanupTree` searches the tree from the root for each unflagged name. Deleting during a single traversal would be faster for large databases.

## Files

- `ForensicAnalysis.java`: my implementation
- Provided by the course: `StdIn`, `Queue`, `TreeNode`, `Profile`, `STR`, the driver, and the input files **[confirm the list]**
