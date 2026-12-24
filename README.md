# SELF-FORGE: Teaching a Small AI to Use Tools, With Rewards

**Personal project (in progress)**

## The simple version
Think of training a puppy with treats: do the right thing, get a treat. SELF-FORGE does this with a small AI. It gets points when it picks the right tool and fills in the right details, and it learns to score higher. This is called **reinforcement learning**.

I run it on a **free** graphics card, so it shows that this kind of training does not need expensive hardware.

## The task
Given a request, the AI must choose the right tool and fill in its inputs correctly. There is also a "none of these" choice, so the AI learns to say "I should not use a tool for this" instead of guessing.

## How the rewards work
The rewards are **checked by code, not opinion**, and the checking code has its own tests, so the AI cannot cheat by writing something that only looks right.

## Honest notes so far
- Learning is real: the early failures fade quickly during training.
- **Status:** the pipeline is built and partly run. I am not reporting a final result number yet, because the final evaluation is not finished.
- **Next:** an experiment on "catastrophic forgetting" (when an AI learns something new and forgets the old).

## Words explained
- **Reinforcement learning:** learning by trial and reward.
- **Abstention:** knowing when not to act.

## About the code
This page explains the idea only. The design details and code are kept private. I am happy to talk about them in an interview.

## Short forms (full names)
- **AI:** Artificial Intelligence

## Contact
Deepu Sasi | deepusasi.ai@gmail.com | [LinkedIn](https://www.linkedin.com/in/deepu-sasi)
