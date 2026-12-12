# Session 2 Reflection

## Q1: How do Issues and pull requests together support change control?
An Issue establishes the formal reason and scope for a change by documenting the context, expected result, and testable acceptance criteria before any code is modified. A pull request then provides a controlled pathway to implement, insect, and discuss the proposed branch changes against those criteria prior to merging into 'main'. By linking the pull request to the Issue with keyword like 'Closes #1', teams maintain end-to-ened traceability from the original requirement to the exact merge commit in version history.

## Q2: Why did the conflict in Part 4 happen, and how could a team reduce such conflicts?
The conflict in Part 4 occured because 'branch-a' and 'branch-b' both branched off the same base commit on 'main' and independently edited the exact same line in 'session2/conflict-demo.md' with different deployment targets ('staging' vs. 'production'). Because Git performs line-based three-way merges and cannot guess human intent, it paused the merge and insertedconflict markers for manual resolution. A team can reduce these conflicts by keeping feature branches short-lived, pulling updates from 'main' frequently, and coordinating task ownership so multiple developers do not edit the same file lines simultaneously. 

## Q3: What would be lost if people merged straight into 'main' without a pull request?
Merging directly into 'main' without a pull request would be eliminate the peer-review checkpoint, allowing unverfied bugs, brokenformatting, or accidental secrets to enter the main codebase unnoticed. It would also break formal traceability because commits would no longer be grouped  under a reviewed proposal link to an approved Issue. Additionally , unresolved merge conflicts or failing checks could destabilizie 'main' for everyone on the team instead of being isolated and resolved safely on a feature branch.
