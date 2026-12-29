---
title: "The Economics of Ambition"
subtitle: "What happens when implementing an idea becomes cheaper than getting permission to implement it?"
description: >-
  If AI allows you to finish the work you were assigned on Monday by Tuesday, who gets to decide what you do on Wednesday morning?

  I've spent the past couple of months experimenting with AI-assisted game development in my spare time. It's changed my thinking about what individual developers can accomplish, what remains difficult about making good games, and how we organize game development teams.

  Some thoughts to close out 2026.
---

I've been playing around with ChatGPT and Claude in my personal time for game development over the past couple of months. The end of the year seems like a good time to summarize my thoughts. I've come to two conclusions for 2026:

Firstly, current frontier models are extremely capable and competent. I've been using AI for programming for a couple of years now. At the start of the year I was still skeptical of the code generated, looking through the details and finding issues because the code didn't fit how I would write it. Now I find myself leaving AI to handle the code, focusing my own engineering efforts on getting AI to consistently produce robust code and catching dubious architectural decisions early.

Secondly, it follows from that delegation that the things only humans can do increasingly become the bottleneck in the game development process. AI cannot know what you are trying to make or judge what feels wrong, and your attention and decision-making throughput are necessarily limited.

I think these two conclusions fundamentally change the economics of game development in three areas in particular: ambition, judgment, and autonomy. As the cost of implementation falls, the ability to make good creative decisions becomes more valuable, and the organizational authority to act on those decisions becomes more consequential.

## The economics of ambition

AI has fundamentally changed what a single developer can do. Current frontier models don't just program, write, and generate images; they also build 3D models, animations, effects, sounds, and music and integrate them into the game. One person can now wield the capabilities of a small studio, with a baseline level of competency in many disciplines of game development.

I think every game dev has had to cut ideas early in production not because they didn't fit into the game, but because they weren't feasible within the time and budget constraints of the project. **However, AI has changed the economics of ambition.** Time and technical knowledge are no longer the hard constraints for implementation they were. A game designer can not only create a working, playable prototype of their idea in an afternoon, but also end up with a more fully formed idea, and convey it to their teammates more accurately, than after several days or even weeks of solo planning work.

Things that previously weren't viable at all for solo developers or small teams are now possible. This extends not just to scope, but also to supplementary features like accessibility and bespoke authoring tools customized to how each developer best works.

I was building a simulation game and experimented with making it playable without sight. Implementing screen reader support throughout the existing game in Godot took less than two hours, and subsequent UI elements would have screen reader support from the outset. A proper release would still require extensive usability testing with visually impaired players, but the implementation cost alone would previously have given me pause.

The time saved in implementation and the assurances gained by using AI to verify and test the game allow developers to dream bigger and reach higher.

## The economics of judgment

However, figuring out what to build still takes time. Nobody has a complete picture of an entire game on day 1, and even if they did that vision can change dramatically through iteration, implementation, and experimentation. **AI can't decide what you want to create.**

Furthermore, implementation being cheap doesn't mean making a quality game is easy. The qualities that make a good game good have not changed. Left to their own devices, the best AI models now will make the most technically competent implementations of the most derivative games.

This means the hard constraint shifts from human implementation to human judgment. Even if the time needed for the playtest, feedback, and fix loop is substantially decreased through improvements in technology and tooling, a 10-hour game still needs 10 hours to play through just once. AI is very good at verifying the game functions technically; AI cannot check whether the game is worth playing.

Assessing if the mechanics are easy enough to understand, testing if the systems are deep enough, checking that the pacing of the narrative beats provides the right amount of emotional investment and catharsis, making sure the swing of a weapon conveys enough weight and power are just some of the things that require human attention and time.

The cool stuff being shown hours or days after a new model releases is essentially tech demos and toys; it still takes time to make a good game. My frozen solid take is that next year we will see the release of multiple well-received "non-slop" heavily AI-assisted games made by developers who care about their vision.

## The economics of autonomy

Much of how we organize game development today makes sense when implementation is expensive and time-consuming. Relatively few people have final creative authority, and a great many people work on implementation. The implementers get some autonomy over their area of expertise, but ultimately many things require the creative authority's approval.

Let's give everyone on a 500-person team organized in that manner access to the latest AI tools. Lots of work that previously took several weeks can be reduced to a couple of days. You’ve got something ready to show on Tuesday. The director is due to look at it on Friday next week, together with what everyone else has made.

**Who gets to decide what you do on Wednesday morning?** Are you going to spend time polishing up what the director may reject with one glance? What if you have an idea you think might fit the game well? Are you able to grab a teammate and build a prototype, or do you need to get the idea approved, the teammate assigned, and have the work scheduled first?

At any given point in time, how many of those 500 people are making progress on something new, how many are waiting for a decision, and how many have ideas to contribute but can't be bothered to overcome the friction of getting something into the project?

When human judgment is the bottleneck, the creative output of a team becomes much more closely related to the number of people empowered to exercise that judgment. Giving developers more powerful tools without giving them greater autonomy may have surprisingly little effect on what a team can produce. On the flip side, a team where everyone has full creative autonomy but poor creative direction will be remarkably fast at making a game nobody wants to play.

I suspect taking full advantage of AI will require a fundamental rethink of how game development teams are organized, from who holds creative authority to how projects are staffed and budgeted. I don't know how to organize hundreds of people so they are not bottlenecked by creative judgment and still end up with one coherent game.

But I think that's the problem to solve.

Some executives will look at what 50 people can accomplish with AI and wonder why they're paying for 500. If I were an executive, I'd be more concerned about competing with someone who's figured out what to do with all 500.

A studio that works it out could make things no small team can, however good the tools get. A studio that doesn't will have given 500 skilled developers the most powerful tools they've ever had, and by Wednesday morning a whole bunch of them will be sitting on their hands waiting for Friday next week.
