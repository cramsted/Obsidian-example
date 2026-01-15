# Goals
Some things to keep in mind:
- "Do not walk faster than you have strength."
- When possible, focus on 1% improvements.
- This is a great time to make, break, and cycle through habits.
- Focus on planning out your leisure time. Make sure it is high quality.
- Link your plans back to your yearly goals.
## Health
---

## Exercise
---

## Media
---

### Books

### Games

### Shows and movies

## New Skills to learn
---

## Social
---

## Financial
---
## Projects
---

# Schedule it out
<%*
const months = [
  "January","February","March","April","May","June",
  "July","August","September","October","November","December"
];

let date = new Date();
let startMonth = date.getMonth();

let output = "";
for (let i = 0; i < 4; i++) {
  const monthIndex = (startMonth + i) % 12;
  output += `## ${months[monthIndex]}\n`;
  output += `---\n\n`;
}

tR += output;
%>