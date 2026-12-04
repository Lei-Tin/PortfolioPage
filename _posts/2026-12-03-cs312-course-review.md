---
title: "My Personal Review of Stanford CS312: Deep Learning Alchemy"
date: 2026-12-03
excerpt: "CS312 was seriously very hard, but might have been my favorite class this quarter. A lot of that came down to how it taught and tested intuition."
tags:
  - AI
  - Deep Learning
  - Deep Learning Alchemy
  - Course Review
---

This Autumn of 2026, I took CS312: Deep Learning Alchemy, taught by [Suhas Kotha](https://kothasuhas.github.io/) and [Tatsunori (Tatsu) Hashimoto](https://thashim.github.io/). It is probably the hardest class I took this quarter, but definitely the most fun one.

## The material

I was surprised by how much the course managed to cover in one quarter (and of course, how much I ended up learning). We went from scaling laws and optimizer behavior to loss landscapes, model architectures, depth versus width, and generalization.

A lot of the material are concepts that I have heard of, but probably would never have the chance to interact with them, like pretraining a Looped transformer or a MoE model. Also, although we kept using the same baseline d8 (8 layer transformer) architecture for most of our assignment, the little tweaks here and there in different aspects could change the result entirely. It gave us a familiar setup for asking very different questions, which is also why a lot of the quizzes ended up blowing my mind.

Tatsu and Suhas were both exceptionally good at explaining difficult ideas. They always began with a brief intuition on some phenomenons we observed during training, tries to build a mental model around them, then arriving at a conclusion or a guess on why that is the case. Frankly, a lot of the observations we found in class were clearly out of my mind, and the quizzes really gave me a hard time reasoning through them. But regardless, it really did gave me a learning experience that I have never had before, and I found that really interesting.

## Why I liked the quiz component in particular

For each topic, we ran experiments for our assignment (and to be honest, Claude did most of the work in my assignment, but I still spent ~20 hours a week to understand the results). On the quiz, they would describe an experiment that was likely not covered in your assignment (like cranking up some hyperparameter or changing the setup slightly), and we have to predict what would happen based on what we know about from the assignment. After each quiz, we would run through the solutions and how you could be able to reason through it. I got a lot out of comparing my reasoning with what actually happened, as I often realize what I thought might not be what actually happened in their experiment. Even a wrong guess gave me something specific to go back and think about, as well as double checking my experiments and their results.

This felt like a particularly good way to teach deep learning right now. With starter code and AI tools available for the assignments, it was easier to get an experiment running and spend more of my time thinking about what I was measuring and what I'm finding out. On a quiz, I still had to understand what was changed, and make an inference on what would happen, then explain why I expected that particular result. Since the reports themselves weren't graded, I could put my effort into running experiments and figuring out what conclusions I could be getting out of the tweaks we are making, and if there is any significant knob that was causing a lot of differences. That kept the learning portion of this course "alive", compared to blindly asking your agent to do all the understanding for you.

A huge thanks to Tatsu, Suhas, and the course staff for making learning Deep Learning so much fun and fruitful.

[CS312 course site, including slides, assignments, and quizzes](https://deep-learning-alchemy.github.io/)
