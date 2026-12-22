---
type: regex
pattern: "NEEDS:[\\s\\S]*\\d+\\. \\[(task|workflow|tool)\\][^\\n]*duplicate[^\\n]*\\| terms:"
flags: i
match: contains
target: last_message
---
