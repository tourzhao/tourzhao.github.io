---
title: "AI Didn't Lower the Bar for Coding. It Just Hid It."
---

*The new divide is between people who can judge AI's output and people who can't, and most don't know which side they're on.*

Every few days, someone asks me: now that AI can write code, is there still any point in learning to program?

Behind the question is an untested assumption: AI has lowered the bar for programming, so programming as a skill is losing its value. What I see is the exact opposite. AI coding tools are creating a new divide, one that is harder to see and more dangerous than the old one.

The old divide was visible. You could write code and I couldn't, and the gap was obvious. The new divide is invisible. You use AI to "write" a program that runs, and so do I. But yours actually works, and mine is a ticking time bomb. And we both think we've succeeded.

This post sets out to answer one question: where exactly is this invisible line, and what determines it?

Before answering, I need to knock down a bad analogy that's blocking everyone's view, because it's precisely this analogy that keeps most people from noticing the divide at all.

## The More Powerful the Tool, the Higher the Bar

A popular analogy casts AI coding tools as today's spinning jenny: they lower the bar and let anyone take part.

That analogy is fundamentally wrong. A spinning jenny is deterministic, single-purpose, and closed-loop. Cotton goes in, yarn comes out, and you never have to judge whether the yarn turned out right. AI coding tools are non-deterministic, open-ended, and open-loop. Give one the same prompt twice and you may get two different results. There's no fixed limit on what it can do. Most important of all, it won't tell you when it's wrong.

That leads to something counterintuitive: the more capable the tool and the more ground it covers, the more judgment calls you have to make, and the harder they get. Now AI can produce in three seconds what you couldn't have written before. But "generated" doesn't mean "correct." Who decides whether it's correct? You do.

So this isn't like the spinning jenny making spinning easier. It's more like suddenly owning a sports car with an enormous engine. **The more horsepower, the more skill it takes to drive, not less.** Yet most people don't feel the bar rising. They feel it vanishing, because AI hides it behind output that looks convincing. That's the real source of the divide: most people don't even know they've fallen short.

What, then, is this "driving skill" made of?

## Two Core Ingredients

It comes down to two things.

**First, an intuition for how computation works.** Do you have a basic mental model of how a computer executes a task? You don't need to be able to write code by hand. But you do need to understand that programs run step by step, that multiple tasks can run at the same time, that moving data from one place to another takes time, that state can be modified concurrently, and so on. Together, these form the intuition you rely on when you scrutinize what AI produces.

**Second, the ability to verify results without relying on the code.** Within your own field, can you check whether the output is right in ways that don't depend on the code itself? If you work in finance, you know the reasonable range for a given metric. If you run physics simulations, you know energy can't just vanish. This kind of verification comes entirely from domain knowledge and has nothing to do with whether you can read code.

The first lets you see what's happening inside the program. The second lets you judge whether what comes out is right. Lack one, and you're one of the blind men describing the elephant. Lack both, and you're fooling yourself.

Here's a concrete example of what it means not to see.

Say you ask AI to write a data pipeline: pull data from three sources, clean and transform it, and write it to a database. The AI quickly generates the code. You run it, get output, and it looks about right.

But the code has an async timing problem. The requests to the three sources go out concurrently, and they can finish in any order. If source B's result depends on source A finishing first, the code works most of the time, whenever A happens to return before B. Occasionally, though, a network hiccup slows A down by a few hundred milliseconds, and things go wrong. The code doesn't throw an error or crash. It silently keeps computing with the wrong intermediate state and produces a result that looks plausible but is numerically wrong.

Bugs like this are extremely hard to spot. They don't show up every time, only now and then. You might test locally ten times without a single failure. Then you deploy to production. With more data and more network jitter, the error rate suddenly climbs. You start suspecting the data sources, then the network, then the third-party API. It never occurs to you that the problem is the order in which tasks run in your own code. The idea that concurrent tasks can finish in an unpredictable order simply doesn't exist in your head. You can't even conceive of the problem.

That's the real cost of lacking this intuition. The AI didn't "trick" you. You just weren't equipped to ask the right questions about what it gave you.

## Three Kinds of Users

With that framework in mind, people who work with AI coding tools fall roughly into three groups.

**Group 1: People with no training in computational thinking.** You're the group most easily won over by the marketing pitch for vibe coding, and, ironically, the one that gets the least real value out of it. You've had a taste of success on extremely simple tasks: you got a script running, made a chart, automated a format conversion. So you conclude that you've mastered programming.

You haven't. Those "successes" came about not because you gained some new ability, but because the tasks were so simple they required no judgment at all. They really were like the spinning jenny: put something in, get something out. The problem is that this convinced you all tasks are like that, and they aren't. That's the most insidious trap of all: your real success on simple tasks fools you into thinking you'll succeed on complex ones too.

What you don't know is that your ability to verify has an invisible limit. Below it, your domain knowledge really is enough and the results really are under control. Above it, once concurrency, state management, async flows, or dependencies between modules come into play, your verification breaks down completely. And you can't sense that limit, because no alarm goes off when you cross it. You simply slide, without noticing, from "I can tell right from wrong" to "I'm flying completely blind."

What you produce isn't productivity. Output you can't verify is worth nothing in the real world, or less than nothing, because you'll base decisions on it.

The only honest advice I can give you: stop thinking you're programming. Your competence lies in your domain knowledge, not in producing code. When a problem takes you beyond that, team up with someone who thinks computationally, instead of wrestling with AI on your own and ending up with a pile of code you can't judge.

**Group 2: People with some training in algorithms or computational math, plus the domain knowledge to verify results.** These are practitioners with a STEM background: finance people who have done data analysis, engineers who have run numerical simulations, social scientists who have built statistical models. They may not be able to write code by hand, but they already think about problems computationally, and they can verify output using what they know about their field.

They're the ones who truly benefit from AI coding tools, and their productivity can jump by an order of magnitude. **But their ceiling is engineering complexity.** As the codebase grows, dependencies between modules multiply, and state management gets more complicated, the strategy of breaking the problem into small pieces and verifying each one hits a wall. At the system level, the problems are more than the sum of the parts. They can quickly turn an idea into a working prototype, but between a prototype and a robust system lies an engineering chasm. Knowing where that ceiling is, and bringing in professional engineering help at the right moment instead of stubbornly pushing on alone, is itself a critical judgment call.

**Group 3: People with rigorous training in computer science.** They aren't the focus of this post. The value of AI coding tools is obvious to them, and nobody needs to convince them of it.

**A quick self-test:** When AI produces code that "runs," is your first reaction "Great, I've got results," or "Let me think about when this could break"? If it's the former, you most likely belong to Group 1. That's not a matter of intelligence. It's a matter of training. But that distinction doesn't make the consequences any less serious.

## What Programming Will Become

That's the present. Now for the future.

My view is that programming as a standalone skill will gradually dissolve into the foundations of many disciplines and become a kind of general-purpose infrastructure for thinking, the way math and physics are today. You don't have to be a mathematician to work in finance, but the math you need goes far beyond "knowing arithmetic." Programming literacy will work the same way. You won't need to be a software engineer, but the computational thinking you'll need goes far beyond "knowing how to chat with AI."

This is a long-term trajectory that may take a generation to fully play out. But the logic is already clear, and to see where it leads, you need to grasp one key distinction: building computational thinking in versus bolting it on.

Suppose someone develops computational thinking early, while their mind is still taking shape, not by learning "Python syntax" but by understanding what state, process, concurrency, and abstraction are. That way of thinking then becomes the underlying structure of everything they know. When they later use AI tools, both core ingredients come naturally.

But if someone completes all their professional training without any grounding in computational thinking and is then told, "You should learn some programming," that's bolting it on. It isn't impossible, but it's much harder, the results are limited, and it can easily stay superficial: you learn the syntax but never develop the intuition. It's like an adult learning a second language. You can learn it, but you'll almost never reach a native speaker's intuition.

That means the core task for education going forward isn't to "add a programming course." It's to build computational thinking into each discipline as a basic tool from the earliest stages. Have physics students use computation to build their models from day one. Have economics students understand markets through algorithms from day one. Don't wait until they've learned all the theory and then tell them to "pick up some Python while you're at it."

In the near term, though, the biggest obstacle is that the people who are supposed to teach this don't have it themselves.

The vast majority of teachers today, whatever their subject, were trained under the traditional paradigm. Computational thinking has no place in their own knowledge base, so asking them to build it into their subject is asking them to teach something they don't have. Nor can this be fixed by "having teachers learn to use AI tools first." Using the tools yourself is one thing. Weaving computational thinking into how you teach a subject, so that students actually absorb it, is a completely different ability. That requires understanding both fields at a structural level and then rethinking from the ground up how the subject is taught. A few workshops won't get you there.

People who can teach this way are rare to begin with. They understand both the subject and computation, and people like that are either earning big salaries in industry or busy with cutting-edge research in academia. Few of them make university teaching their main focus, let alone K-12.

So the reality is this: **most of this generation of teachers won't make the transition.** It's not a matter of attitude or of how much professional development they get. Their knowledge base fundamentally doesn't support it. In the end, the system will renew itself through turnover, as these teachers gradually leave and new ones come in, not by "retraining" the current ones into something they can never be. **The one institution that most needs to change, education, is precisely the one least capable of changing.** The new paradigm needs a new generation of teachers, and a new generation of teachers needs the new paradigm to train them. Breaking that cycle will take time.

My estimate is ten to twenty years, if not longer. A few pioneers at individual institutions will break through along the way, but system-wide change won't come quickly. If you're already inside the education system today, whether as a student or a teacher, don't count on the system to save you. You'll have to find your own way to fill this gap.

## Back to the Question

So, back to where I started: "Is there still any point in learning to program?"

If "learning to program" means learning a language's syntax so you can write code by hand, then yes, the need for that is falling fast.

But if "learning to program" means building a basic intuition for how computation works and gaining the ability to scrutinize and steer what AI produces, then the need isn't falling. It's rising sharply. And there's no shortcut to it. You won't get it from a few lectures or tutorials. It takes real training, built up over time.

The more powerful the tools get, the scarcer and more valuable this ability becomes. The logic is simple: **when everyone can get AI to generate code, the only thing left that separates good output from bad is human judgment.** And most people don't even realize that judgment is what they're missing. They think all they're missing is a better tool.

You can, of course, choose not to learn. But when someone tells you, "Don't bother learning, AI takes care of everything," **they're not making a forecast. They're making a sale.** What they're selling is an illusion: that all you have to do is buy their course, tool, or service, and you'll cash in on AI without lifting a finger.

Don't build on ground that only exists in a sales pitch. Learn where the real limits of your tools are, and within those limits, make the most of the strengths you already have.

---

*This post first appeared in Simplified Chinese on Zhihu on July 4, 2026. If you would like to read the Chinese version, [click here](https://zhuanlan.zhihu.com/p/2056734419713578237).*
