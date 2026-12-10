# 👋 Welcome to my app

```sql
SELECT * FROM projects WHERE id = 'study_buddy'
```
{: .query bind="projects" #my_project }

**{= my_project.first.name }** — {= my_project.first.story }

I chose this project because when I was studying for my COMPSCI 251 exam, I understood things better when someone walked me through a practice problem. I wanted an easier way to find someone who had already taken the class and could help me get unstuck.

My aim: Social impact. I want UWM students who are stuck on a topic to have a free way to get help from another student.

My twist: Start with UWM computer science and information science courses. Students can post the exact topic they’re stuck on, like Java inheritance, and connect with someone who passed the same class for a quick 20-minute study session.