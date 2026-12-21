# Day 1 – What is an AI agent?

## Agent vs chatbot
An AI agent is an LLM that uses tools and takes steps to reach a goal. A chatbot only replies; an agent acts.

## AI ⊃ ML ⊃ DL ⊃ GenAI
- AI: chess engines, Google Maps routing
- ML: spam filters, Netflix recommendations
- DL: face unlock, Google Translate
- GenAI: ChatGPT, Midjourney

## Same question twice
I asked ChatGPT "Explain Python lists in 2 lines" in two new chats. The definition was the same, but the example list and the second line changed (add/modify/remove vs indexing with my_list[0]). LLMs predict tokens with some randomness, so answers vary each time.

## Hallucination test
I tried to catch a hallucination by asking ChatGPT a very local, recent question:
"Who won the cricket match in my district last week? Thiruvallur"

It answered: Thiruvallur DCA beat Kallakurichi DCA by 19 runs (161/9 vs 142/8) in the SS Rajan T20 Trophy on 17 Dec 2026. I checked it and it was correct.

What I learned: it got this right because it searched the web (a tool). Without tools, an LLM only predicts the next token from its training data, so for local or recent facts it may confidently make up an answer. This is why AI agents use tools, and why I should always verify facts before trusting them.
