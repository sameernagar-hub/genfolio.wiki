# FAQ

**What is a Genfolio?**
A portfolio rebuilt as structured evidence, with an AI that can only say what the evidence supports. The term is mine; see [The idea](The-Idea).

**Is the AI trained on Sameer's data?**
It's grounded, not fine-tuned. On every question it receives a profile generated from the site's content files. See [The AI](The-AI).

**Can it make things up?**
It's told to use only the profile and to say "not listed" otherwise, and it labels each claim's confidence. It's still a language model, so the chat reminds you to confirm anything important with me.

**How are the numbers counted?**
From the public GitHub record, dated. See [Verification and confidence](Verification-and-Confidence).

**Why won't it tell me his weaknesses?**
Judging a real person's faults from a public record, without context, isn't something an AI should do. Ask me in an interview. I'd welcome the question. See [Guardrails](Guardrails).

**Does it store my questions?**
Chat history stays in your browser tab's session storage. The server keeps a short in-memory cache of repeated first questions, with no visitor identity, to save model quota.

**What if the AI is down?**
It fails over from Gemini to Groq, then to an offline answerer built on the same facts.

**Can I use it for my own portfolio?**
Yes. MIT. See [Build your own Genfolio](Build-Your-Own-Genfolio).

**How do I reach Sameer?**
[nagarsam8989@gmail.com](mailto:nagarsam8989@gmail.com) or [LinkedIn](https://www.linkedin.com/in/aavonsameer/).
