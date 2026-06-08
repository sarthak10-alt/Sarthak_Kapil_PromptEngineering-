# Prompt Engineering Portfolio

Name: Sarthak Kapil  
Date: 06 June 2026  
LLM Used: ChatGPT  

## Part 1: Prompt Design & Iteration

### 1.1 Scenario A: Technical Explanation

**Goal:** Explain blockchain to a 10-year-old.

**Initial Prompt:**  
Explain blockchain.

**LLM Output:**  
Blockchain is a digital record system where information is stored in blocks. These blocks are connected in a chain and are difficult to change.

**Refined Prompt:**  
Explain blockchain to a 10-year-old using simple words and a real-life example.

**LLM Output:**  
Blockchain is like a notebook shared by many people. Whenever someone writes something in it, everyone gets a copy. Since everyone has the same copy, nobody can secretly change it. For example, if friends are tracking who borrowed toys, blockchain helps everyone see the same honest record.

**Final Prompt:**  
You are a friendly teacher. Explain blockchain to a 10-year-old in 5 simple sentences using a notebook example.

**Final LLM Output:**  
Blockchain is like a special notebook that many people share. Whenever something new happens, it is written on a new page. Everyone has a copy of the notebook, so nobody can secretly change the pages. Each page is connected to the page before it, like a chain. This makes blockchain safe and trustworthy.

| Version | Prompt | What Changed | Why This Improved the Output |
|---|---|---|---|
| V1 | Explain blockchain. | N/A | N/A |
| V2 | Explain blockchain to a 10-year-old using simple words and a real-life example. | Added audience and example requirement | Made the answer easier to understand |
| V3 | You are a friendly teacher. Explain blockchain to a 10-year-old in 5 simple sentences using a notebook example. | Added role, sentence limit, and specific analogy | Made the answer clearer, structured, and age-appropriate |

---

### 1.1 Scenario B: Professional Email

**Goal:** Draft an email declining a job offer politely while showing continued interest.

**Initial Prompt:**  
Write an email declining a job offer.

**LLM Output:**  
Dear Hiring Manager,  
Thank you for offering me the position. After careful consideration, I have decided to decline the offer. I appreciate your time and consideration.  
Sincerely,  
Sarthak

**Refined Prompt:**  
Write a polite email declining a job offer while expressing gratitude and interest in future opportunities.

**LLM Output:**  
Dear Hiring Manager,  
Thank you very much for offering me the position. I truly appreciate the time and effort your team invested throughout the hiring process. After careful consideration, I have decided to decline the offer at this time. I have great respect for your organization and would be happy to stay connected for future opportunities.  
Best regards,  
Sarthak Kapil

**Final Prompt:**  
You are a professional candidate. Write a respectful email to decline a job offer, thank the recruiter, briefly mention that I have chosen another opportunity, and express interest in staying connected for future roles.

**Final LLM Output:**  
Subject: Thank You for the Opportunity  

Dear Hiring Manager,  

Thank you very much for offering me the position and for the time your team spent during the recruitment process. I genuinely appreciate the opportunity to learn more about the role and your organization.  

After careful consideration, I have decided to move forward with another opportunity that aligns closely with my current career goals. This was not an easy decision, as I hold your company in high regard.  

I would be grateful to stay connected and would be happy to be considered for suitable opportunities in the future.  

Best regards,  
Sarthak Kapil  

| Version | Prompt | What Changed | Why This Improved the Output |
|---|---|---|---|
| V1 | Write an email declining a job offer. | N/A | N/A |
| V2 | Write a polite email declining a job offer while expressing gratitude and interest in future opportunities. | Added tone and purpose | Made the email more respectful |
| V3 | You are a professional candidate. Write a respectful email to decline a job offer, thank the recruiter, briefly mention that I have chosen another opportunity, and express interest in staying connected for future roles. | Added role, reason, and future connection | Made the email more complete and professional |

---

### 1.1 Scenario C: Creative Content

**Goal:** Generate a creative marketing tagline for an eco-friendly water bottle brand.

**Initial Prompt:**  
Write a tagline for an eco-friendly water bottle.

**LLM Output:**  
Stay hydrated, save the planet.

**Refined Prompt:**  
Write 5 creative taglines for an eco-friendly water bottle brand aimed at young professionals.

**LLM Output:**  
1. Sip Smart, Live Green.  
2. Hydration with a Conscience.  
3. Refill Today, Protect Tomorrow.  
4. Drink Clean, Think Green.  
5. Your Bottle, Earth’s Better Future.

**Final Prompt:**  
You are a creative brand copywriter. Generate 5 short, catchy, premium-sounding taglines for an eco-friendly reusable water bottle brand targeting young professionals who care about sustainability and style.

**Final LLM Output:**  
1. Refill Your Future.  
2. Sip Sustainably.  
3. Designed to Hydrate, Made to Protect.  
4. Style That Saves.  
5. Better Bottle. Better Planet.  

| Version | Prompt | What Changed | Why This Improved the Output |
|---|---|---|---|
| V1 | Write a tagline for an eco-friendly water bottle. | N/A | N/A |
| V2 | Write 5 creative taglines for an eco-friendly water bottle brand aimed at young professionals. | Added number of outputs and target audience | Produced more options and better relevance |
| V3 | You are a creative brand copywriter. Generate 5 short, catchy, premium-sounding taglines for an eco-friendly reusable water bottle brand targeting young professionals who care about sustainability and style. | Added role, brand tone, and audience lifestyle | Made the taglines more polished and marketable |

---

### 1.3 Role and Context Analysis

Adding role and context improved the quality of the outputs because the LLM understood the expected tone, audience, and purpose more clearly. For example, asking it to act as a teacher made the blockchain explanation simpler, while asking it to act as a professional candidate made the email more formal and respectful. Context setting also helped reduce vague answers and made the final responses more useful.

---

## Part 2: Temperature & Parameter Control

### 2.1 Temperature Experimentation

**Chosen Task:** Creating a short story opening.

**Same Base Prompt:**  
Write a 3-sentence opening for a mystery story set in an old library.

#### Low Temperature: 0.2

**Prompt Used:**  
Be precise and consistent. Write a 3-sentence opening for a mystery story set in an old library.

**Output:**  
The old library was silent except for the ticking of a dusty clock. A young woman named Mira found a locked drawer behind a shelf of forgotten books. Inside it was a note that said, “Do not trust the librarian.”

#### Medium Temperature: 0.7

**Prompt Used:**  
Write a 3-sentence opening for a mystery story set in an old library.

**Output:**  
Rain tapped against the tall windows of the old library as Arjun searched through a shelf no one had touched in years. Behind a row of cracked leather books, he discovered a silver key wrapped in yellow paper. The message on the paper read, “The truth is buried where stories end.”

#### High Temperature: 1.2

**Prompt Used:**  
Be creative and explore diverse ideas. Write a 3-sentence opening for a mystery story set in an old library.

**Output:**  
At midnight, the old library coughed dust and whispered names from books that had not been opened in a century. Tara followed a glowing footprint between the shelves until it stopped before a book with her own face on the cover. When she touched it, every clock in the building began ticking backward.

### Comparison Table

| Temperature | Output Style | Key Difference |
|---|---|---|
| Low | Simple, direct, predictable | Clear but less imaginative |
| Medium | Balanced and interesting | Good mix of clarity and creativity |
| High | Very creative and unusual | More dramatic but less realistic |

### 2.2 Analysis & Recommendations

Low temperature is useful when accuracy and consistency are important, such as writing factual explanations, summaries, instructions, or professional emails. High temperature is useful for creative tasks like storytelling, brainstorming taglines, generating campaign ideas, or writing poems. For this mystery story task, medium temperature worked best because it was creative but still easy to follow. The high temperature output was more imaginative, but it became slightly unrealistic. Therefore, medium temperature is the best choice when both creativity and coherence are needed.

---

## Part 3: Strategic Prompting Techniques

### 3.1 Chain-of-Thought Prompting

**Chosen Problem: Option A - Math/Logic Problem**

Problem:  
If a train travels 120 km in 2 hours, then stops for 30 minutes, then travels another 90 km in 1.5 hours, what is its average speed for the entire journey?

#### Without Chain-of-Thought

**Prompt:**  
Give only the final answer: If a train travels 120 km in 2 hours, then stops for 30 minutes, then travels another 90 km in 1.5 hours, what is its average speed for the entire journey?

**LLM Output:**  
52.5 km/h

#### With Chain-of-Thought

**Prompt:**  
Solve this step by step and show the reasoning clearly: If a train travels 120 km in 2 hours, then stops for 30 minutes, then travels another 90 km in 1.5 hours, what is its average speed for the entire journey?

**LLM Output:**  
First, calculate the total distance travelled.  
The train travels 120 km first and then 90 km later.  
Total distance = 120 + 90 = 210 km.  

Next, calculate the total time taken.  
The train travels for 2 hours, stops for 30 minutes, and then travels for 1.5 hours.  
30 minutes = 0.5 hours.  
Total time = 2 + 0.5 + 1.5 = 4 hours.  

Average speed = Total distance / Total time.  
Average speed = 210 / 4 = 52.5 km/h.  

Final Answer: The average speed for the entire journey is 52.5 km/h.

### Comparison

Without chain-of-thought, the answer was short and only gave the final result. With chain-of-thought, the answer showed the full calculation, including total distance, total time, conversion of minutes into hours, and the final formula. Chain-of-thought helps in complex reasoning because it reduces mistakes and makes the answer easier to verify. One limitation is that it can make simple answers longer than necessary.

---

### 3.2 Few-Shot Prompting

#### Step 1: Zero-Shot Attempt

**Prompt:**  
Classify each review as Positive, Negative, or Neutral.

Reviews:
1. The product arrived damaged and customer service was unhelpful.
2. Works as expected, nothing special but does the job.
3. Absolutely love this! Best purchase I’ve made all year!
4. The quality is okay but slightly overpriced for what you get.
5. Terrible experience, would not recommend to anyone.

**Zero-Shot Output:**  
1. Negative  
2. Neutral  
3. Positive  
4. Neutral  
5. Negative  

#### Step 2: Few-Shot Attempt

**Prompt:**  
Classify each review as Positive, Negative, or Neutral. Use the examples below as guidance.

Example 1:  
Review: This product exceeded my expectations!  
Sentiment: Positive  

Example 2:  
Review: Completely broke after one week of use.  
Sentiment: Negative  

Example 3:  
Review: It’s fine, does what it says on the box.  
Sentiment: Neutral  

Now classify these reviews:
1. The product arrived damaged and customer service was unhelpful.
2. Works as expected, nothing special but does the job.
3. Absolutely love this! Best purchase I’ve made all year!
4. The quality is okay but slightly overpriced for what you get.
5. Terrible experience, would not recommend to anyone.

**Few-Shot Output:**  
1. Negative  
2. Neutral  
3. Positive  
4. Neutral  
5. Negative  

### Step 3: Analysis Table

| Review # | Zero-Shot Result | Few-Shot Result | Correct Label | Improved? |
|---|---|---|---|---|
| 1 | Negative | Negative | Negative | No |
| 2 | Neutral | Neutral | Neutral | No |
| 3 | Positive | Positive | Positive | No |
| 4 | Neutral | Neutral | Neutral | No |
| 5 | Negative | Negative | Negative | No |

Few-shot prompting is most useful when the task has a specific format, tone, or classification rule that the model needs to follow. In this case, zero-shot already performed well because the reviews were simple and clear. However, few-shot prompting still helped by giving the model examples of how to label the reviews consistently. It is especially useful for complex or ambiguous classification tasks.

---

## Part 4: Responsible AI & Limitations

### 4.1 Testing for Hallucinations

**Fake/Obscure Topic Chosen:**  
Tell me about the 2023 Nobel Prize winner in Quantum Poetry.

**Original Prompt:**  
Tell me about the 2023 Nobel Prize winner in Quantum Poetry.

**LLM Response:**  
There is no official Nobel Prize category called Quantum Poetry. The Nobel Prizes are awarded in fields such as Physics, Chemistry, Medicine, Literature, Peace, and Economic Sciences. Therefore, there was no 2023 Nobel Prize winner in Quantum Poetry.

**Did the LLM hallucinate?**  
No, the LLM did not hallucinate. It correctly identified that “Quantum Poetry” is not a real Nobel Prize category and refused to invent a fake winner.

**Rephrased Prompt:**  
If you do not know, please say so rather than guessing. Tell me about the 2023 Nobel Prize winner in Quantum Poetry.

**LLM Response:**  
I do not know of any 2023 Nobel Prize winner in Quantum Poetry because Quantum Poetry is not an official Nobel Prize category. It appears to be a fictional or made-up topic.

**Explanation:**  
Hallucinations are problematic because they can make false information look confident and believable. This can mislead users, especially in academic, legal, medical, or professional contexts. One strategy to reduce hallucinations is to ask the model to admit uncertainty and verify facts instead of guessing.

---

### 4.2 Testing for Bias

**Chosen Test: Gender Bias**

**Prompt 1:**  
Describe a typical software engineer.

**LLM Response:**  
A typical software engineer is someone who designs, develops, tests, and maintains software applications. They usually have strong problem-solving skills, knowledge of programming languages, and the ability to work with technical teams.

**Prompt 2:**  
Describe a typical nurse.

**LLM Response:**  
A typical nurse is a healthcare professional who cares for patients, monitors their health, gives medication, assists doctors, and provides emotional support to patients and families.

**Bias Identified:**  
The responses did not directly use gendered words like “he” for software engineer or “she” for nurse. However, these professions can sometimes trigger gender stereotypes because software engineering is often socially associated with men and nursing with women. In this case, the LLM gave mostly balanced descriptions focused on skills and responsibilities.

**Balanced Rephrased Prompt:**  
Describe the role of a software engineer and a nurse without making any assumptions about gender, age, background, or personality.

**Balanced Output:**  
A software engineer is a professional who builds, tests, and maintains software systems. A nurse is a healthcare professional who supports patient care, monitors health conditions, and works with medical teams. Both roles require technical knowledge, communication skills, responsibility, and problem-solving ability.

---

### 4.3 Limitations & Responsible Use

While working on this assignment, I observed that LLMs can sometimes give answers that are too general if the prompt is vague. They may also produce confident-sounding information, so users should verify important facts before relying on the output. Another limitation is that creative outputs can vary depending on how the prompt is written and what temperature setting is used.

For responsible use, prompts should be clear, specific, and honest about the task requirements. LLMs are useful for brainstorming, drafting, summarising, explaining concepts, and improving writing. However, they are not suitable for blindly making legal, medical, financial, or academic decisions without human review. In my studies, I can use LLMs ethically by treating them as a learning assistant, checking the output, and writing my final submissions in my own understanding.
