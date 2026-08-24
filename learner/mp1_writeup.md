# MP1 Prompt Comparison Writeup for Week 5 Graded Mini Project

## 1. Which strategy won, and on what dimension? (Accuracy? Parse rate? Cost?)

Based on the comparison table, few-shot prompting performed best overall in terms of deterministic accuracy  with a mean score of 3.0 out of 3. It also had a 100% parse rate and a latency of 1.440 s. Chain-of-thought had the highest LLM judge score of 4.0 out of 4 but its accuracy was lower at 2.8 out of 3 and it had the highest latency. All four strategies achieved a 100% JSON parse rate, so parsing was not a differentiating factor in this experiment. Zero-shot and structured prompting had lower costs than few-shot and chain-of-thought.

## 2. What surprised you? Either a strategy worked better than expected, or worse, or a specific snippet failed in a way you didn't predict.

I was surprised that few-shot prompting achieved perfect mean accuracy even though we explicitly provided a persona and JSON schema for the structured strategy. I expected the structured approach to perform at least as well because the task involved extracting fixed fields. I was also surprised that chain-of-thought received the highest judge score despite not having the highest deterministic accuracy. This shows that LLM-based evaluation and exact field-by-field evaluation can produce different conclusions and can vary.

## 3. For *your* capstone domain, which strategy would you reach for first? Justify in 2-3 sentences.

For my capstone domain, I would reach for few-shot prompting first since it performed well. My capstone involves analyzing logs and answering questions based on different patterns and formats, so examples could help the model understand the expected input and output behavior. Based on this experiment, few-shot prompting also provided the best deterministic accuracy while maintaining a 100% parse rate.

## 4. If you had another day, what would you try next? (Different model? More snippets? Different prompts?)

I would like to try out more snippets with multiple examples of different styles along with various prompts while also seeing how the responses may vary for different models. I would also like to test whether combining few-shot examples with structured output constraints could improve accuracy without increasing cost too much and check out other ways of improving responses and play around with temperature a bit as well.