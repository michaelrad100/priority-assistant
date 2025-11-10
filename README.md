# 🎯 Priority Assistant — AI Task Management System

A conversational, priority-driven task management system designed to work with any AI assistant (Claude, ChatGPT, etc.). No apps, no complex tools — just you, your AI, and a simple conversation.

Priority Assistant helps you figure out what to do next by automatically organizing your tasks by priority and suggesting the most important thing to focus on.

## ⚡ What is this?

This is a complete task management framework that helps you prioritize and focus. Your AI assistant:
- Organizes tasks by priority automatically
- Renumbers everything when you complete tasks
- Suggests what to do next based on your energy level
- Helps you maintain momentum with minimal friction

**Think of it as: A smart todo list that knows what matters most.**

## 🎬 Quick Start (3 minutes)

1. Copy the entire [SYSTEM.md](./SYSTEM.md) file
2. Paste it into a new chat with your AI assistant (Claude, ChatGPT, etc.)
3. Ask the AI: "Please acknowledge you understand this system"
4. Start adding tasks: `- Buy groceries`
5. Mark things done: `done` or `#3 done`

That's it. Your AI now manages your task list.

## ✨ Key Features

### 🔢 Smart Priority System
Tasks are automatically organized by category:
1. **Job/Career** (always top priority)
2. **Learning & Skills**
3. **Financial**
4. **Anywhere Tasks**
5. **Home Tasks**

### 🧠 Energy-Aware Suggestions
The system suggests tasks based on time of day:
- Morning: Job applications, learning
- Afternoon: Admin, financial tasks
- Evening: Easy home tasks

### 🎯 Built-in Workflows
Special flows for common activities:
- **Job applications**: 4-step guided process
- **Break time**: Suggests 5-min restorative activities
- **Done celebration**: Acknowledges momentum after 3+ completions

### 🔧 Recovery Commands
If things get messy:
- `renumber` — Clean up task numbers
- `show pending` — See paused tasks
- `show all tasks` — Full list refresh
- `what's next` — Get next priority

## 📋 Example Conversation

```
You: - Apply to Product Manager role at TechCorp

AI: Added to Job/Career (task #1). This is now your top priority.

You: - Learn Python basics

AI: Added to Learning & Skills (task #2). 

You: done

AI: ✓ Removed task #1 (Apply to PM role). 
   Next up: Learn Python basics (task #1)

You: break

AI: Take 5: Stretch and walk around the block 🚶
```

## 🎨 Why This Works

**Momentum over perfection** — The system prioritizes forward motion. No endless reorganizing.

**Context persists** — Your AI remembers your priorities, energy patterns, and workflow preferences.

**Minimal cognitive load** — Just type tasks naturally. The system handles categorization and ordering.

**Portable** — Works with any AI that accepts markdown. No lock-in.

## 🛠️ Customization

The system is fully adaptable:

### Change Priority Order
Edit the category hierarchy in the system file to match your life priorities.

### Add Custom Categories
Insert specialized categories (Health, Side Projects, etc.) after the core five.

### Modify Break Activities
Replace default break suggestions with what works for your space.

### Adjust Job Flow
Not job hunting? Repurpose the 4-step flow for client proposals, creative projects, etc.

## 📚 What's Included

- **SYSTEM.md** — Complete system documentation (copy this to your AI)
- **README.md** — This file
- **LICENSE** — MIT (use freely, modify as needed)

## 🤔 Who Is This For?

- **Job seekers** who need to stay organized during their search
- **Freelancers** juggling multiple projects and admin tasks
- **Students** balancing coursework, applications, and life
- **Anyone** who wants a conversational task manager without another app

## 🚀 Advanced Usage

### Multiple Contexts
Run separate task systems for work vs. personal (just start new chats with the same system).

### Team Coordination
Share pending tasks with your AI, then delegate to team members manually.

### Weekly Reviews
Built-in Friday review prompts help you assess pending items.

### Time-Based Tasks
Set scheduled reminders (AI will prompt you when dates arrive).

## 🧪 How I Built This

I developed this system over several months of daily use with Claude. Key insights:

1. **Simplicity wins** — Started complex, stripped it down to essentials
2. **Priority is everything** — Job tasks always float to top (game changer during job search)
3. **Energy awareness matters** — Suggesting hard tasks when tired = failure
4. **Celebration helps** — Brief acknowledgment after 3 completions keeps motivation high
5. **Portability is key** — System works with any AI, no vendor lock-in

## 🤝 Contributing

This is a living system! If you:
- Add useful categories
- Improve the workflow
- Create variations for specific use cases (students, parents, executives)
- Find bugs or edge cases

...please open an issue or PR. Let's make this better together.

## 📝 Version History

**v2.0** (November 2025)
- Energy-aware suggestions
- Failure recovery commands
- Done celebration triggers
- Streamlined job application flow

**v1.0** (2024)
- Core priority system
- Basic task lifecycle
- Break protocol

## 📄 License

MIT License — Use it, modify it, share it. Just keep it open.

## 🙏 Acknowledgments

Built with [Claude](https://claude.ai) by Anthropic.

Inspired by Getting Things Done (GTD), Bullet Journal, and hundreds of conversations about what actually works for staying productive.

---

## 💬 Questions?

Open an issue and I'll respond! Always interested in hearing how people adapt this system.

---

**Ready to try it?** Copy [SYSTEM.md](./SYSTEM.md) and paste it into your AI assistant now. Takes 30 seconds.