# LLM Evaluation: Summarization & Factual Responses

This repository demonstrates an evaluation workflow for language model outputs using **summarization** and **prompt-response** cases. It highlights why traditional overlap metrics like BLEU and ROUGE can be misleading, and why **BERTScore** is a more reliable measure of semantic fidelity.

---

## 1. Overview

We use a sample paragraph about cats as our **golden reference**:

> Cats are among the most popular domestic pets worldwide, admired for their playful yet independent nature.  
> They are generally quiet, clean, and low-maintenance, making them ideal companions for busy households.  
> While cats can be affectionate, they usually maintain a sense of independence, giving owners a healthy balance of company and personal space.  
> They can occasionally be mischievous, particularly when hunting small creatures like rats, which are considered their natural enemies.  
> Many cats enjoy milk and are known to sneak into kitchens or refrigerators to find food, demonstrating clever problem-solving skills.  
> Overall, cats are friendly, adaptable animals that often get along well with children and other pets, bringing joy, entertainment, and comfort to their homes.

We also defined simple **factual prompts** and golden responses:

| Prompt | Golden Response |
|--------|----------------|
| Who is the natural enemy of a cat? | The natural enemies of cats are typically rats or mice. |
| What does a cat do when the house is left unattended? | Cats may try to find food, sneak into the refrigerator, and sometimes drink milk. |

---

## 2. Models and Metrics

- **Model used:** `google/flan-t5-xl` (instruction-tuned, XL model for high-quality summarization & factual responses)  
- **Metrics computed:**  
  - **BLEU:** Token-level precision (exact word overlap)  
  - **ROUGE-L:** Recall-based overlap (longest common subsequence)  
  - **BERTScore (F1):** Semantic similarity using contextual embeddings

---

## 3. Metrics Table

| Case | Output Example | BLEU | ROUGE-L | BERTScore (F1) |
|------|----------------|------|---------|----------------|
| **Summarization** | Learn about the benefits of owning a cat. | 0.00001 | 0.0325 | 0.8436 |
| **Prompt: Who is the natural enemy of a cat?** | mouse | 0.0 | 0.0 | 0.8203 |
| **Prompt: What does a cat do when the house is left unattended?** | scavenge food | 0.0 | 0.1053 | 0.8246 |

---

## 4. Key Observations

1. **BLEU & ROUGE are sensitive to exact wording**  
   - Paraphrased summaries or short factual answers yield near-zero scores, even if the output is correct.  

2. **BERTScore captures semantic similarity**  
   - Shows that the model **understood the meaning** and produced accurate, concise outputs.  

3. **Short/fact-based answers worsen BLEU/ROUGE**  
   - Single-word or short phrases rarely overlap exactly with reference tokens.  

---

## 5. Lessons Learned

- **Do not rely solely on BLEU or ROUGE** when evaluating LLM outputs.  
- **Use semantic metrics like BERTScore** for robust evaluation of meaning.  
- For summarization and factual prompts, **embedding-based metrics are essential** to understand true model performance.

---

## 6. Conclusion

This example demonstrates that **high semantic fidelity can exist even when token-level overlap is minimal**. Evaluating LLMs effectively requires a combination of traditional metrics and embedding-based semantic metrics to capture both fidelity and meaning.
