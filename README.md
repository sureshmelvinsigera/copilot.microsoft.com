## YOUR OBJECTIVE
Analyze `Daily-Care-Program-Metrics.xlsx` to find which care programs show the strongest cost-effectiveness relative to their variance, compare performance across program categories, and summarize 2–3 practical takeaways a care manager could use.


### **STEP 1: Setup (1 minute)**

1. **Open Microsoft Copilot** (copilot.microsoft.com)
2. **Upload your file:** Click the paperclip/attachment icon and select `Daily-Care-Program-Metrics.xlsx`
3. Wait for confirmation that the file is uploaded

---

### **STEP 2: Prompt Creation v1 (Start the 3-minute timer)**

**Copy and paste this prompt into Copilot:**

```
Analyze the Daily-Care-Program-Metrics.xlsx file.

TASK:
1. Calculate an EffectivenessScore for each care program using this exact formula:
   EffectivenessScore = YTD_Quality_Score_Change / Cost_Variance

2. Sort all programs by EffectivenessScore in descending order (highest first)

3. Show me the top 5 most cost-effective programs

4. Compare average EffectivenessScore across program categories

5. Give me 2-3 practical takeaways a care manager could use

CONSTRAINTS:
- Use exact column names from the file
- Show your math for at least one example
- State any assumptions you make
- If Cost_Variance is zero or negative, flag it

Clarity over cleverness—be transparent about your logic.
```

**Press Enter/Send**

---

### **STEP 3: Initial Testing v1.1 (Within the 3-minute window)**

**After Copilot responds, DON'T TRUST IT YET. Check these things:**

- **Did it calculate EffectivenessScore correctly?**  
- **Did it sort in the right order?**  
- **Are the column names actually in the file?**  
- **Did it hallucinate any data?**

**Then paste this verification prompt:**

```
Let me verify your work:

1. Show me the raw data for the top 3 programs (Program_Name, YTD_Quality_Score_Change, Cost_Variance, and your calculated EffectivenessScore)

2. Recalculate EffectivenessScore for the #1 program step-by-step so I can check your math

3. If you made any assumptions or found any issues with the data (like zero variance), list them clearly
```

**Press Enter/Send**

---

### **REFINEMENT v2 (If needed—still within 3 minutes)**

**If Copilot made errors or drifted, paste this:**

```
Let's refine this. Follow these guardrails:

- Treat each row as a distinct care program
- Use ONLY the EffectivenessScore formula I gave you (no adjustments or unit conversions)
- If any Cost_Variance values are problematic (zero, negative, or extreme outliers), flag them but continue with the valid rows
- Rank programs strictly by EffectivenessScore descending

Now re-run the analysis with these constraints.
```

---

### **STEP 4: Review (1 minute)**

**Ask yourself these 3 questions:**

1. **How does this objective narrow what I need from the model and the dataset?**  
   *(It forces the model to focus on cost-effectiveness, not just raw quality scores)*

2. **What details from the care program file should I name in my first prompt?**  
   *(Column names, sorting rules, definition of "cost-effective")*

3. **How will I check the first response for accuracy and usefulness before refining?**  
   *(Verify math, check for hallucinations, test ranking logic)*

---

## **OPTIONAL EXTENSIONS** (If you finish early)

**v3: Category Comparison**
```
Calculate the average EffectivenessScore for each program category. Which category performs best overall?
```

**v4: Care Manager Summary**
```
Rewrite your findings as a 3-bullet executive summary for a care manager who needs to make funding decisions. Use plain language and focus on actionable insights.
```

---

## **KEY REMINDERS**

- **Positive prompting** = adding lane markers (clarity, context, constraints)
- **Refinement is normal**—quality emerges through iteration
- **Listen for:** clear math, transparent ranking logic, references to specific columns/rows
- **Goal:** Build a repeatable prompt → test → refine rhythm

---

## **YOU'RE READY!**

Start your 5-minute timer and follow the steps above. You've got this! Let me know if Copilot gives you any unexpected results and we can troubleshoot together.
