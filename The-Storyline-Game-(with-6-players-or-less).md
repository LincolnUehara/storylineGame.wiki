The master will define some random items, and the group will write a story in which all these items should appear.

Each player is allowed to write only one sentence.

The story will be held on a single txt or markdown file. The players should _git pull_ from repository, create a branch and include your line, commit and make a pull request to the repository. The pull request will be made one at a time in order.

### Example

Master define the items and starts the story:
```markdown
[ITEMS]
PIZZA
ASYLUM
"I NEED TO WATCH NETFLIX."
PURPLE

[STORY]
**John woke up from his bed.**
```

Player A commit:
```markdown
[ITEMS]
PIZZA
ASYLUM
"I NEED TO WATCH NETFLIX."
PURPLE [OK]

[STORY]
John woke up from his bed. **He takes over his purple blanket and sits on the corner.**
```

Player B commit:
```markdown
[ITEMS]
PIZZA
ASYLUM
"I NEED TO WATCH NETFLIX."
PURPLE [OK]

[STORY]
John woke up from his bed. He takes over his purple blanket and sits on the corner.
**He feels a headache because stayed watching series for 8 hours without interruption.**
```

Player C commit:
```markdown
[ITEMS]
PIZZA
ASYLUM
"I NEED TO WATCH NETFLIX."[OK]
PURPLE [OK]

[STORY]
John woke up from his bed. He takes over his purple blanket and sits on the corner.
He feels a headache because stayed watching series for 8 hours without interruption.
**"I need to watch Netflix again, I'm sure need to watch the final chapter.", said John sleepily.**
```