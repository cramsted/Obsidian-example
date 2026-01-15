---
creation date: 2023-09-03 23:23
modification date: Sunday 3rd September 2023 23:26:14
tags: [dailynote, weeklynote]
---
# Housekeeping
---
- [ ] check emails, texts and other messaging apps
- [ ] look over finances
	- Go over personal spending for the month
- [ ] review seasonal plan
- [ ] review and plan chores for the week
- [ ] Check OALUG discord
- [ ] check calendar
- [ ] review [[Upcoming TODOs]]
- [ ] review currently active projects
- [ ] Come up with your focus areas for this week
# Calendar
---
- Mon 
	- 
- Tues 
	- 
- Wed 
	- 
- Thurs 
	- 
- Fri 
	- 
- Sat 
	- 
- Sun 
	- weekly review
	- monthly review

<%*
let dv = app.plugins.plugins["dataview"].api;

// Get all weekly notes that came before the current weekly note
let weeklyNotes = dv.pages("#weeklynote")
   .where(p => p.file.ctime < dv.date("now"))
   .sort(p => p.file.ctime);
// Find the most recently created weekly note
let lastWeekly = weeklyNotes.sort(p => -p.file.ctime)[1];
let lastWeeklyTime = lastWeekly.file.ctime;
let formattedLastWeekly  = dv.date(lastWeeklyTime).toFormat("yyyy-MM-dd")

let recentDailies = dv.pages("#dailynote and -#weeklynote")
    .where(page => page.file.ctime > lastWeeklyTime)
    .sort(p => p.file.ctime);
	
// Output
tR += "# Daily Notes Created Since Last Weekly Note:\n"
tR += "---\n"
recentDailies.forEach(p => {
	tR += `- [ ] [[${p.file.name}]]\n`
})
%>
# Focus Areas
---

# TODOs
---
![[Upcoming TODOs]]
# People
---
![[Conversations.base]]

# Media Lists
---
## Books
**Keep the list to no more than ~3 books actively being read at any one time**
![[Book Base.base]]

# Projects
---
**No more than 1-2 projects running at any one time**
![[Weekly Planning Project Base.base]]

