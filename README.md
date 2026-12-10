# Ex.No.4 – EXP 4: Generate the Prompt and Evaluate It for Different Prompt Patterns

## DATE: 11/12/2026

## REGISTER NUMBER: 212225060082

## Aim:
To design prompts using different prompt engineering techniques, compare their outputs across different AI tools, and evaluate their effectiveness using a rubric-based evaluation method.

The following prompt patterns are used:

1. Zero-shot Prompting
2. Few-shot Prompting
3. Chain of Thought Prompting
4. Persona Pattern
5. Reverse Prompting
6. Graph Prompting
7. Active Prompting

## Explanation:
An e-commerce company wants to improve its online shopping experience using Generative AI. The AI system helps customers discover products, understand product details, track orders, and resolve common issues.

The same e-commerce use case is used to demonstrate all seven prompt engineering techniques.

---

## Procedure:

### 1. Define the Scenario and Use Case

- **Scenario:** An online shopping platform wants to develop an AI-powered shopping assistant to help customers with product recommendations, order tracking, customer reviews, and return-related queries.
- **Target Audience:** Online shoppers, e-commerce managers, and customer support teams.

**Main Objectives:**
- Recommend suitable products based on customer requirements.
- Improve customer satisfaction through quick responses.
- Help customers understand product features and pricing.
- Reduce the workload of customer support teams.
- Improve the overall online shopping experience.

### 2. Prompt Generation for Different Prompt Patterns

#### A. Zero-shot Prompting

**Explanation:** Zero-shot prompting means giving an instruction to an AI tool without providing any examples.

**Prompt:**

"Suggest three useful accessories for a student who uses a laptop for online classes and explain one important benefit of each accessory."

**Sample Output (AI Tool 1 – ChatGPT / AI Tool 2 – Gemini):**

1. **Wireless Mouse:** Makes navigation easier and improves comfort while using a laptop.
2. **Laptop Stand:** Improves screen position and helps maintain a comfortable sitting posture.
3. **Headphones with Microphone:** Helps students listen clearly and communicate during online classes.

**Observation:** The AI generated suitable recommendations directly from the given instruction without requiring examples.

#### B. Few-shot Prompting

**Explanation:** Few-shot prompting provides a few examples to guide the AI in producing similar outputs.

**Prompt:**

"Classify the following customer reviews based on sentiment and issue category using the examples given below.

Example 1:
Review: 'The product arrived on time and works perfectly.'
Sentiment: Positive | Category: Product Quality

Example 2:
Review: 'My order arrived three days late.'
Sentiment: Negative | Category: Delivery

Example 3:
Review: 'The package was slightly damaged, but the product is fine.'
Sentiment: Neutral | Category: Packaging

Now classify this review:

Review: 'The headphones sound great, but the battery drains very quickly.'"

**Sample Output:**

Sentiment: Neutral | Category: Product Quality

**Observation:** The AI followed the format of the given examples and classified the new customer review.

#### C. Chain of Thought (CoT) Prompting

**Explanation:** Chain of Thought prompting encourages the AI to solve a problem through clear intermediate steps before providing the final answer.

**Prompt:**

"A customer purchases a smartwatch priced at ₹5,000. The store provides a 10% discount and charges ₹100 for delivery. Calculate the final amount payable. Show the calculation step by step."

**Sample Output:**

- **Step 1:** Original price of the smartwatch = ₹5,000.
- **Step 2:** Discount = 10% of ₹5,000 = ₹500.
- **Step 3:** Discounted price = ₹5,000 - ₹500 = ₹4,500.
- **Step 4:** Add delivery charge = ₹4,500 + ₹100.
- **Final Amount:** ₹4,600.

**Observation:** The AI divided the calculation into simple steps and provided the correct final amount.

#### D. Persona Pattern

**Explanation:** Persona prompting assigns a specific role to the AI so that it responds according to that role and its expertise.

**Prompt:**

"Act as an experienced e-commerce customer support executive. A customer has received a damaged mobile phone after placing an online order. Provide a polite response and explain the steps the customer should follow to report the issue."

**Sample Output:**

"Hello! We are sorry to hear that your mobile phone arrived damaged.

Please follow these steps so that we can assist you:

1. Open your order details in our shopping application.
2. Select the option 'Return or Replace'.
3. Upload clear photographs of the damaged product and packaging.
4. Submit your request for verification.

Our support team will review your request and guide you through the available resolution options.

Thank you for your patience!"

**Observation:** The AI responded professionally and politely, matching the assigned customer support role.

#### E. Reverse Prompting

**Explanation:** Reverse prompting allows the AI to ask questions first to collect the necessary information before generating the final output.

**Prompt:**

"I want to create a personalized product recommendation for a customer visiting my online shopping website. Before suggesting any products, ask me five important questions to understand the customer's requirements."

**Sample Output:**

1. What type of product are you looking for?
2. What is your preferred budget?
3. Which brand do you prefer, if any?
4. What important features are you expecting?
5. Do you have any specific purpose or usage requirements?

**Observation:** The AI asked relevant questions to collect customer preferences before generating personalized product recommendations.

#### F. Graph Prompting

**Explanation:** Graph prompting represents information through nodes and relationships. It helps the AI understand how different entities are connected.

**Prompt:**

"Create a structured knowledge graph for an e-commerce shopping system using the following entities: Customer (Arun), Product (Laptop), Category (Electronics), Brand (Dell), Order (ORD1025), and Review (5-Star). Represent the connections using Node → Relationship → Node format."

**Sample Output:**

- (Customer: Arun) → [PLACED] → (Order: ORD1025)
- (Order: ORD1025) → [CONTAINS] → (Product: Laptop)
- (Product: Laptop) → [BELONGS_TO] → (Category: Electronics)
- (Product: Laptop) → [MANUFACTURED_BY] → (Brand: Dell)
- (Customer: Arun) → [WROTE] → (Review: 5-Star)
- (Review: 5-Star) → [GIVEN_FOR] → (Product: Laptop)

**Observation:** The AI represented the relationships between customers, products, orders, brands, and reviews in a structured format.

#### G. Active Prompting

**Explanation:** Active prompting allows the AI to identify missing information and ask relevant questions before generating a more accurate response.

**Prompt:**

"A customer sends the following message to an online shopping support chatbot:

'I want to return my order.'

Identify the missing information required to process the return. Ask the customer the most important clarifying questions before providing further assistance."

**Sample Output:**

The AI identifies that the following information is missing:

1. What is your Order ID?
2. Which product do you want to return?
3. What is the reason for returning the product?
4. When did you receive the order?

**Clarifying Response:**

"Sure! I can help you with your return request. Please share your Order ID, the product name, and the reason for returning it. I will help you with the next steps based on the store's return policy."

**Observation:** The AI identified missing details and requested additional information instead of making assumptions about the customer's return request.

---

### 3. Evaluation Using Rubrics

The generated outputs can be evaluated using a rubric-based method. Each prompt pattern is rated on a scale of 1 to 5.

**Evaluation Criteria:**

- **Reasoning:** How well the AI understands and processes the instruction.
- **Correctness:** Whether the generated output is accurate and relevant.
- **Output Quality:** Whether the response is clear, organized, and useful.

**Sample Evaluation Table:**

| Prompt Pattern | Reasoning | Correctness | Output Quality |
|---|---:|---:|---:|
| Zero-shot | 4 | 5 | 4 |
| Few-shot | 4 | 5 | 5 |
| Chain of Thought | 5 | 5 | 5 |
| Persona | 4 | 5 | 5 |
| Reverse | 4 | 5 | 4 |
| Graph | 5 | 5 | 5 |
| Active | 5 | 5 | 5 |

*Note: These are illustrative evaluation scores for the sample outputs, not actual measured results from separate AI tools.*

### 4. Comparison Across Different AI Tools

The same prompts can be tested using ChatGPT and Gemini to compare their responses.

| Evaluation Criteria | ChatGPT | Gemini |
|---|---|---|
| Understanding the prompt | To be evaluated | To be evaluated |
| Accuracy of response | To be evaluated | To be evaluated |
| Output formatting | To be evaluated | To be evaluated |
| Relevance to the use case | To be evaluated | To be evaluated |

**Comparison Method:**

1. Enter the same prompt into both AI tools.
2. Collect the generated responses.
3. Compare their accuracy, clarity, and relevance.
4. Assign scores using the evaluation rubric.
5. Identify which prompt pattern produces the most useful output for each task.

---

## Conclusion:

In this experiment, seven different prompt engineering techniques were successfully designed and applied to an AI-powered E-Commerce Shopping Assistant. Each technique demonstrated a different way of interacting with Generative AI. Zero-shot prompting generated direct recommendations, while Few-shot prompting improved output consistency through examples. Chain of Thought prompting helped solve calculations step by step, and Persona prompting produced professional customer support responses. Reverse and Active Prompting helped collect missing information, while Graph Prompting represented relationships between different e-commerce entities. The rubric-based evaluation provided a structured way to assess the quality of the generated outputs. Overall, the experiment demonstrated that selecting the appropriate prompting technique can improve the accuracy, clarity, and usefulness of AI-generated responses.

## Result:

The prompts for all seven prompt engineering patterns were successfully designed and applied to the E-Commerce Shopping Assistant use case. Their outputs were evaluated using a rubric-based method, and a comparison framework was prepared for testing different AI tools.
