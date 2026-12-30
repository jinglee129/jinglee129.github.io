---
title: How I use LLMs (Andrej Karpathy)
math: true
---

Below is my summary of [Andrej's YouTube video](https://www.youtube.com/watch?v=EWvNQjAaOHw). It does a great job of explaining big-picture LLM concepts to a non-technical audience like myself, but it also contains beginner practitioner tips that might seem obvious to existing users. I've compiled the video into a write-up, keeping the LLM concepts and practical tips I found useful. I'd highly recommend this video to regular practitioners who want an entry-level understanding of what is happening under the hood.

An LLM is a probabilistic predictive program. In the pre-training stage, a large amount of information from the internet is compressed into a zip file. Post-training puts an assistant's personality on top of this closed-box information.

When you start a new chat, you and the model take turns adding text chunks (tokens) into a one-dimensional, ordered list called the context window. During their turn, models can also use tools, such as internet search, which let them reach beyond what they learned in training.

![Diagram: three training stages set the model's parameters before release. In a chat, you, your files, internet search and Python all add tokens to one ordered list, the context window, which the model reads to add the next token.](/assets/how-i-use-llms.svg)
*How an LLM chat works, redrawn from Andrej's whiteboard*

During the entire training phase of a model (all 3 stages), parameters are tuned, just like a regression. For example, before training, given "The capital of France is", the model guesses nonsense. During training, it sees the correct next word, "Paris", and every parameter adjusts so that "Paris" becomes likelier. This process repeats. After training, the parameters are fixed. When you chat, your tokens pass through the parameters, and out come the probabilities for the next token.

## A more detailed explanation of the stages

Training happens in three stages, and each stage adjusts the parameters.

During pre-training, the model is fed a huge amount of internet text, and it learns to predict the next token. This forms its knowledge base. The information stops at a specific date, called the knowledge cutoff.

A pre-trained model only knows how to continue internet documents, so if you feed it a question, it might return more questions. Post-training takes that pre-trained model, trains it on sample chats, and makes it answer like an assistant.

Reinforcement learning (RL) is done through trial and error with a score. The model attempts a problem many ways, and whatever led to a right answer gets reinforced.

A thinking model is one that had this extra RL. It writes out a long chain of reasoning before answering, so it is slower but better at hard maths, code and logic.

## What "probabilistic" means

The model assigns every possible next token a probability, conditional on all the tokens before it:

$$
P(\text{next token} \mid \text{token}_1, \text{token}_2, \ldots, \text{token}_n)
$$

This is why context is important. The more relevant tokens you feed the model, the more the probabilities converge on the desired outcome.

There are two implications. Firstly, frequency matters; facts repeated all over the internet are remembered well, while niche facts are blurry. Secondly, probabilistic models can hallucinate. They produce a probable next token, whether or not they know the answer.

## Tools

By default, a model is a closed box with no internet and no calculator. Tools let it reach outside that box. The model asks for a tool, the app runs it, and the result is added to the context window as more tokens.

[Internet search](https://www.youtube.com/watch?v=EWvNQjAaOHw&t=1864s) pulls web pages into the context window, so it is useful for anything recent or niche. [Deep research](https://www.youtube.com/watch?v=EWvNQjAaOHw&t=2520s) combines internet search with thinking. The model searches, reads, works out what is missing and searches again, often for many minutes, before writing a report with citations.

A [Python interpreter](https://www.youtube.com/watch?v=EWvNQjAaOHw&t=3547s) lets the model write and run code, so it can calculate exact sums and plot charts instead of guessing. Claude's [artifacts](https://www.youtube.com/watch?v=EWvNQjAaOHw&t=4132s) run code inside the chat to create diagrams, flashcards and small apps. [Cursor](https://www.youtube.com/watch?v=EWvNQjAaOHw&t=4450s) is a separate app that edits the code files on your computer.

You can also [upload files](https://www.youtube.com/watch?v=EWvNQjAaOHw&t=3090s) or paste text yourself. The model then reads the actual words, instead of vaguely recalling them from training.

## Modalities

Modalities are the formats of inputs and outputs, such as text, images, audio and video. A model only reads tokens, so each format is converted into tokens in its own way.

[Images](https://www.youtube.com/watch?v=EWvNQjAaOHw&t=6000s) are cut into a grid of small patches, and the patches are lined up in a row. [Audio](https://www.youtube.com/watch?v=EWvNQjAaOHw&t=5269s) is broken down into its frequencies over time and cut into short windows. Each patch or window is matched to the closest one in a fixed set, and that match is the token. Andrej's guess is that [video](https://www.youtube.com/watch?v=EWvNQjAaOHw&t=6550s) is just a series of still images.

Some modalities are native, which means the model handles the tokens directly. For example, in advanced voice mode the model hears and speaks audio, so it can change its tone. Others are bolted on, which means a separate model translates first. For example, dictation turns your speech into text, so the main model never hears your voice.

## Habits I found useful

[Know which model you are using](https://www.youtube.com/watch?v=EWvNQjAaOHw&t=1086s) and what tools it has, because that determines its limits and the type of hallucination to look out for. A closed model answers from training, so its facts might be outdated or made up. A model with internet search has real sources but can still misread them, so check the citations.

[Don't read books alone](https://www.youtube.com/watch?v=EWvNQjAaOHw&t=3290s). Paste in the chapter, ask for a summary, then read it yourself and ask questions along the way.

[Ask for a conceptual diagram](https://www.youtube.com/watch?v=EWvNQjAaOHw&t=4330s) of a chapter or topic. This is great for visual learners like myself, because you can see how the ideas link together.

[Transcribe images first](https://www.youtube.com/watch?v=EWvNQjAaOHw&t=6140s). Check that the model read everything correctly before asking your question.

[Use memory](https://www.youtube.com/watch?v=EWvNQjAaOHw&t=6790s) to give the model more context. It saves facts about you and adds them to the start of each new chat, so you don't have to repeat yourself.
