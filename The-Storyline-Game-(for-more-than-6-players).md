The players will be divided in two or more groups. The master could define some random items that should appear in the story, some other items one group could define for others, e.g. group A defining some items to group B and vice versa.

The story should held by one character, and the story will be held on a single txt or markdown file.

Everybody in a group will do pull request with own phrase, and the other group, by vote, will accept one of pull request. Consequently each group will submit only one sentence.

### Example

The master defines the items and starts the story:
```markdown
[GROUP A ITEMS]
PIZZA
ASYLUM

[GROUP B ITEMS]
"I NEED TO WATCH NETFLIX."
PURPLE

[STORY]
**John woke up from his bed.**
```

Each one um group A submit a phrase:
- Person 1: "The smell of yesterday's **pizza** fills his nose in the morning."
- Person 2: "Getting up from the bed, he accidentally steps barefoot at **pizza**."
- Person 3: "He stares at the clock thinking what he did yesterday."
- Person 4: "The smell of the **pizza** bothers him, then he decides to get up quickly."

Since there's no reference to **pizza** in Person 3 pull request, group B chose this phrase to continue the story:
```markdown
[GROUP A ITEMS]
PIZZA
ASYLUM

[GROUP B ITEMS]
"I NEED TO WATCH NETFLIX."
PURPLE

[STORY]
John woke up from his bed.**He stares at the clock thinking what he did yesterday.**
```