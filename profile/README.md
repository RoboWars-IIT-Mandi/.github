# Contributing Guidelines

This guide outlines how we expect all contributors — across all domains (software, mechanical, electrical, simulation, etc.) — to work in a clean, organized, and trackable manner.

---

## Workflow Simplified

**1. Everything starts with an Issue**
Every change in a repo must be tracked. Before writing code, check the **Issues** tab (see *RoboWars2025* for examples).
* **If the task exists:** Open it and assign yourself to it.
* **If it doesn't exist:** Create a new Issue, describe the task, and assign yourself.

**2. Create a Branch**
Never push directly to `main`. You must work in a separate branch.
* **Easy Method:** Go to the Issue page → "Development" section (right sidebar) → Click **"Create a branch"**.
* **Manual Method:** Create a branch from the repo homepage using the naming convention below.

**3. Code & Pull Request (PR)**
Make your changes in your specific branch. When the task is done:
1.  Open a **Pull Request (PR)** from your branch to the `main` branch.
2.  In the PR description, you **must** mention the Issue number (e.g., "Closes #12" or "Fixes #12").
3.  Assign your Lead as the **Reviewer**.

---

## 🔁 Git & Workflow Policy

### 🔸 Issue-Driven Development

All changes (features, bug fixes, updates) **must start with an assigned GitHub Issue**.

* **No direct commits** without a corresponding issue.
* Open a GitHub issue **before** starting development and get it assigned to yourself.
* All **PRs must reference the issue number** they are solving using GitHub’s linking syntax (e.g., `Fixes #12`).
* If any sub-parts or problems arise while working, create **sub-issues** linked to the main issue.

### 🔸 Branch Naming Convention

Branches must be named using the following format:

```
issue-<issue-number>-<short-description>
```

Examples:

* `issue-42-fix-imu-reading`
* `issue-101-update-cad-gearbox`

Each PR should:

* Be from one of the above branches.
* Reference the issue it's addressing.
* Be clearly descriptive in its title and body.
* Address and resolve all the comments (if any) from the reviewers before the merge (the merge should be made via squash and merge).

### 🔸 Pull Requests (PRs)

* All code or design contributions must go through a **Pull Request to `main` or `master`**.
* No direct commits are allowed on `main`/`master`.
* PR titles and descriptions should clearly state:

  * What the change is doing
  * What issue it addresses (you can also link it in the PR’s Development section)
  * Any dependencies or related PRs
  * A short video demo (if applicable)

**Reviewer & Assignee Rules:**

* Add your **leads as reviewers** on every PR.
* Add all people working on the PR (including yourself) as **assignees**.

If multiple PRs address the same issue (for example, different subtasks):

* All of them must reference the **same issue**.
* Link all relevant branches and PRs **within the issue thread**.

---

## 📌 Issue Closure Protocol

Upon completing a task/feature/bug fix:

* **Close the main issue** and all **related sub-issues**.
* Ensure all comments and feedback under the issue thread are addressed.
* While closing an issue:

  * Attach a **video demonstration** that proves the issue has been fully resolved.
  * Clearly state what was done and that all sub-issues have been completed.

---

## 🎥 Documentation with Videos

For **any contribution** involving domain-specific results, include a **video demo**. Examples include:

* ✅ Mechanical: CAD assembly animation, FEA result walkthrough
* ✅ Electrical: Simulation or schematic demo
* ✅ Software: Terminal demo, UI recording, simulation walkthrough

Attach this video directly in the PR or provide a link to an accessible location.

---

## ✅ Best Practices

* Use meaningful commit messages.
* Do not upload irrelevant or large binary files unless required.
* Keep branches and PRs small and focused.
* Squash commits before merging to `main`.
* Clean up stale branches after merging.

---

## 🔐 Responsibility and Maturity

Branch protection is **not enforced by default**. We trust contributors to:

* Never commit directly to `main`/`master`
* Get the PR reviewed from any of the leads or even your peers to ensure that it’s double checked before the merge.
* Always add leads as reviewers and all contributors as assignees on PRs.
* Work on branches and create clean PRs
* Avoid unnecessary or irrelevant commits

---

## 🆘 Need Help?

If anything is unclear or you’re stuck: Ask your domain lead

---

### 💬 GitHub Discussions & Idea Sharing

We highly encourage all contributors and team members to actively use the **GitHub Discussions** tab to:

* Ask questions (Q\&A)
* Share interesting ideas or project enhancements
* Vote and engage in polls
* Post results or updates in **Show and Tell**
* Contribute to domain-specific threads under **Technical Discussions** (Electrical, Mechanical, Software, etc.)

> 💡 **Have an idea or a question? Don’t hesitate — start a discussion!**
> Whether you're brainstorming a new feature or seeking feedback on a challenge, this space is open to all members.

Engaging in Discussions ensures we:

* Promote open collaboration and opinions of others
* Build knowledge across teams
* Document context for future contributors

---

# **Welcome to the RoboWars at IIT Mandi**

This is our central hub for collaboration, design, and development as we prepare for robot combat competitions.

We're excited to have you here. This document is a quick introduction to get you familiar with what we do.

---

## **What is Robot Combat?**

It’s a massive sport, and for us, it's the ultimate hands-on project. It's a thrilling way to learn and apply skills across multiple disciplines. As a member, you'll get to dive into:

* **Mechanical Design:** Learning to create robust chassis, powerful weapons, and armor from scratch.  
* **Electronics:** Gaining hands-on experience wiring motors, controllers, and communication systems that can survive intense combat.  
* **Strategy & Programming:** Figuring out how to out-drive opponents and code your bot for precise, reliable control.  
* **Teamwork & Project Management:** Collaborating with peers, organizing tasks, and bringing a complex project to fruition.

It's one of the fastest and most exciting ways to see your ideas go from a 3D model to a physical, working machine, even if you've never built a robot before.

---

## **Get Inspired**

To get a real feel for the sport, the best way is to watch it in action. We'll be holding interviews soon. Watching these videos is a great way to get familiar with the sport, and it'll give us plenty to chat about when we meet\! As you watch, consider what kind of robot you'd be excited to build or what role within the team interests you most\!

* **BattleBots Highlights:** [Best DESTRUCTION Moments on BattleBots | Discovery](https://www.youtube.com/watch?v=_XXNOId62us)  
* **Minotaur(**which our current bot is based on**):** [Minotaur's Most BRUTAL Fights\!](http://www.youtube.com/watch?v=vgjSrJ022lo) and the classic [Blacksmith vs. Minotaur - BattleBots](http://www.youtube.com/watch?v=GkbAcwYix7I)  
* **Fun smaller weight class bots:** Check out the [NHRL \- YouTube](https://www.youtube.com/@NHRL/videos) channel, [Pepe Silvia vs Baphomutt - RCL Championship 2025](https://www.youtube.com/watch?v=8EayQLtK7S0)

### **The Indian Scene**

* **RoboWars in India:** [International Robowars at Techfest, IIT Bombay](https://www.youtube.com/watch?v=_QuCKtoRjFg), [Bhagat(india)🇮🇳 vs Lavan (iran) 🇮🇷 vs blanka botz GAMA(india)🇮🇳](https://www.youtube.com/watch?v=zfpH-kWZSFA)  
* **Right Here at Home:** [Robo Wars at IIT Mandi XPECTO 2025](https://www.instagram.com/p/DH2mK2hKWTa/)

---

## **GitHub repos**

This GitHub organization hosts all our work. As a new member, these are the two repositories to know:

1. 🤖 [**RoboWars2025**](https://github.com/RoboWars-IIT-Mandi/RoboWars2025): This is the primary repository for our next competition robot. It contains all active design and development.  
2. 📚 [**ResourcesAndNotes**](https://github.com/RoboWars-IIT-Mandi/ResourcesAndNotes): This is our club's shared knowledge base. You'll find essential resources like the **RioBotz Combat Robot Tutorial**, links to builder channels (like **Robert Cowan**'s), datasheets, and learnings from past years.

---

## **How to Get Started**

We are looking for enthusiastic and curious individuals who are eager to learn. **Please don't worry if you're new to robotics or feel you don't have enough experience.** Your passion is more important than your prior knowledge, and we're here to help you grow.

### **1\. Your First Step**

A great place to start is this video. It explains how to get involved from the very beginning.

* **Introduction:** [Introduction to Robot Combat & How to Get Involved](https://youtu.be/-fyxuHzDUaY)

Some more resources \-

* [Guides, Parts & Rules \- Bristol Bot Builders](https://bristolbotbuilders.com/guides/)  
* [Technical T-Rex \- YouTube](https://youtube.com/playlist?list=PL81yBUG7TPX3YobSTwZxAxG0zWuV7_iCy)  
* [HackSmith Industries \- Autonomous BattleBot series](https://youtube.com/playlist?list=PLbncXbXlaNQemX6I22vQD6zWfIzIN9eOb&si=2kCAovtRMOpSYfVD)

### **2\. Explore Our Resources**

* Browse the [**ResourcesAndNotes**](https://github.com/RoboWars-IIT-Mandi/ResourcesAndNotes) repo. This is your primary tool for learning. Review the guides and tutorials to build your foundational knowledge  
* [Ask Aaron: questions and answers about combat robots](http://runamok.tech/AskAaron.html) \- the best website for combat robotics  
* [RioBotz Combat Robotics Tutorial](https://www.riobotz.com/riobotz-combot-tutorial) \- A foundational resource that remains highly valuable. 
* [Combat Robot Resource Guide](https://docs.google.com/document/d/1tXSzwzEM2jNGjZ2KYn00ldeHvEru0y3_zlNkVw-F9iI/edit?tab=t.0) \- mentions almost everything you need to know

### **3\. In-Depth Tutorial Playlists**

For those who want to dive deeper, we've also compiled these excellent playlists from experienced builders. They cover a wide range of topics from beginner basics to advanced design principles.

* [Dharmesh's playlist](https://youtube.com/playlist?list=PL-J3Z4jgTeRIK82cnPfHplTtjLZPiWxO7)  
* [Battlebots Tutorials \- YouTube](https://youtube.com/playlist?list=PL0zMZkIMIyC8z7O2rIMjmEsKnhU_e7VIk)  
* [BATTLEBOTS INSIDE LOOK "SECRETS OF" \- YouTube](https://youtube.com/playlist?list=PLAGL87hyEX__PwQwPzO97GTsQLsL6eHOn)  
* [Battlebot Inspirations](https://youtube.com/playlist?list=PLMb7dpHIKFI51kfYfWugCzDzBn5m5Jk-M)  
* [Combat Robot tutorials \- YouTube](https://youtube.com/playlist?list=PLS8Mq0vc8p3ITl15fpOhZ-tfmtj6-BxAO)  
* [Combat Robots Breakdowns](https://youtube.com/playlist?list=PL7ZREVUWq2q5EOABNaMr1XkwLzG7X_7Q0)

We look forward to meeting you\! If you have any questions please reach out to \- 

Dharmesh Sahu (B24033@students.iitmandi.ac.in) : \+91 9691156334

