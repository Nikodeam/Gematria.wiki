# Roadmap v0
Following page is a roadmap and general place to keep track of the updates and features complete or coming to Gematria.  
All of this is also available on the [Discord server](https://discord.gg/aAa348YGe4) in an easier and far more frequently updated format.

# Todo | 7
### ⚙️ Vision and communication
Llama 3.2 now supports vision capabilities, therefore functionality needs to be worked on so that were not only limited by text, voice and gifs would be next step that I would really like to include.
### ⚙️ New functionality that spread to a wider use case
New heavy features that are like building blocks (addons), available but by no means required (simplicity is our goal with this toolbox at all levels).
### ⚙️ Improvement and simplification wherever possible
Now that I have this stable version I can start playing around without a single worry, creating different versions that can later be merged into stable releases.

# Todo | 6
### ✅ Fingers crossed last steps to iron out everything and push to GitHub  
Woohoo!
### ✅ Updated Workflow Functionality  
1. Update chat history  
2. Store in vector database  
3. Embed historical messages  
4. RAG retrieves relevant context  
5. Pre-process history and format for input

# Todo | 5
### ❌ Langchain integration  
To be seen…
### ✅ Left on read (not even)  
Fix the issue where LLMs decide to simply stop receiving input (messages from testers and recording chat history) and generating output.
### ✅ Skip response “function”  
Remove the function that would allow the LLMs to simply not respond at all, instead add the ability for the LLMs to start/create/continue a convo themselves with a 50% probability rate every 3 mins of chat inactivity.
### ✅ Minimal polish race line  
Current issue of LLMs refusing to reply at all after one step each, only continuing to do so after a restart, additionally refusing to record chat history, needs fixing asap. After this is fixed, I can move onto having these LLMs running for extended periods of time, hosting on GitHub, and getting more testers.
### ✅ GitHub release  
Host on GitHub, open source, and additional testing + help from others. Before this, need to polish to minimum functionality.
### ✅ Model diversification  
More diverse models and bots online instead of the current 4 running baseline Llama (1/4) and Hermes 3 (3/4).

# Todo | 4
### ✅ True Identity  
Handing out preset identities to the LLMs was a very stupid thing to do, fun but not useful. Instead, the goal is to develop on the LLMs and have them generate their own identities.

# Todo | 3
### ✅ Remove turn-taking mechanism  
New listening and delay mechanism.
### ✅ Fix database duplication issues  
Prev: Hallucination by dirtying the chat history database. Split up db into two for each LLM its own.
### ✅ Improve RAG functionality  
Feed more info.
### ✅ Prevent system prompt repetition  
Only for startup prompt.
### ✅ Fix message role assignment in the database  
Prev: One LLM speaks, the other listens and dirties data by tagging the speaking LLM as a user, not an assistant.
### ✅ Implement a listening mechanism with a 3-second delay  
LLM sees message, debugs, waits 3 sec, if new message, debug and wait 3 more sec, and so on.

# Todo | 2
### ⚙️ History management  
Right now, there are still a lot of weak spots in the way that history functions. Different users are split into different groups (this might be ok, no problem with it yet), but need to prepare for the addition of more LLMs and making the history database available to multiple at once, with the capability of adding more. One way would be having a lightweight LLM that manages the history and appropriately disperses queries and responses. HARD AS FUCK and the earlier this is tackled the better. (Needs more testing and guardrails)
### ✅ SQLite  
Transaction-like message history upkeep.
### ✅ Retrieval Augmented Generation - RAG  
Kind of like an LLM but for fetching JSON data, quickly analyzing what topics from history are relevant if at all, and throwing them in to help generate a response that has some understanding of history. + Saves a ton of tokens and speeds up, - need to see how well it actually works.
### ✅ 2nd Model  
Much wow! Winston Churchill is here!
### ✅ Turn-based mechanism  
A turn-based mechanism with a 3/5 sec penalty during which the models listen to the conversation, and only then generate replies.

# Todo | 1
### ✅ Persistent History  
Capability of LLMs to keep track of message history even after restart and updates to code. Note to think of a system to simplify old history, don’t need to cripple LLMs and hardware with old junk. (2 possible thoughts:  
A. Erase, not that great of an idea.  
B. Pass all queries through a dedicated LLM first, and then to appropriate models. That way, the handler optimizes and flags history after time.)
### 💤 Two-way interactions  
Includes, but not limited to, adding support for LLMs to access message reactions, gifs via giphy API, and image recognition/generation.