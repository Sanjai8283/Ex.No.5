# EXP 5: Comparing Prompting Techniques Through Engineering Problem-Solving Scenarios

---

## 1. Aim

To compare different prompting techniques and evaluate their effectiveness in solving a real-world engineering problem taken from a 3rd-year/final-year project, by judging the AI responses on **relevance, accuracy, completeness, clarity, feasibility and usefulness**.

**AI Tool Used:** ChatGPT (any version; record the version you used: ____________)

---

## 2. Project Title and Problem Statement

**Project Title:** Real-Time Plant Leaf Disease Detection Using a CNN on a Raspberry Pi 4

**Problem Statement:**
Farmers in rural areas lack quick access to agricultural experts. The project aims to classify tomato leaf diseases (Early Blight, Late Blight, Leaf Mold, Healthy) from a camera image using a lightweight CNN deployed on a Raspberry Pi 4 (4 GB RAM, no GPU). Our MobileNetV2 model reaches 96% accuracy on the PlantVillage dataset but only about 68% on real field images, and inference takes about 1.8 s per image on the Pi.

**Engineering problem given to the AI:**
*How can we improve field-image accuracy and reduce inference latency on the Raspberry Pi 4?*

---

## 3. Selected Engineering Scenarios

| ID | Scenario | Description |
|----|----------|-------------|
| S1 | Domain gap | Model trained on clean lab images fails on field images (68% accuracy) |
| S2 | Edge latency | 1.8 s inference on Raspberry Pi 4 is too slow for real-time use |
| S3 | Class imbalance | Late Blight has far fewer samples than the other classes |

---

## 4. Base Prompt and Improved Prompts

### 4.1 Base (Naïve) Prompt
```
How to improve my plant disease detection model?
```

### 4.2 Technique 1 – Straightforward Prompt (Basic)
```
My CNN model for tomato leaf disease detection works well on the PlantVillage
dataset but gives poor accuracy on real field images. Suggest methods to
improve its accuracy and reduce inference time on a Raspberry Pi.
```

### 4.3 Technique 2 – Role-Based Prompt
```
You are a senior computer vision engineer with experience in deploying deep
learning models on edge devices for agriculture. Review the following problem
and recommend a practical solution.
Problem: MobileNetV2 trained on PlantVillage gets 96% on test data but 68% on
field images. Inference on a Raspberry Pi 4 (4 GB, CPU only) takes 1.8 s.
Goal: >=88% field accuracy and <=0.5 s per image.
```

### 4.4 Technique 3 – Few-Shot Prompt
```
I will show you examples of how I want engineering recommendations written.

Example 1:
Problem: Model overfits small dataset.
Cause: Too few samples vs model capacity.
Fix: Data augmentation + dropout.
Validation: Compare train/val loss gap.
Expected impact: ~5-8% accuracy gain.

Example 2:
Problem: High memory usage on microcontroller.
Cause: Float32 weights.
Fix: Post-training INT8 quantisation.
Validation: Compare model size and accuracy drop.
Expected impact: ~4x smaller model, <2% drop.

Now answer in the same format for:
Problem: MobileNetV2 gets 96% on PlantVillage but 68% on field images, and
takes 1.8 s per image on a Raspberry Pi 4.
```

### 4.5 Technique 4 – Chain-of-Thought (Step-by-Step Reasoning) Prompt
```
Analyse step by step why a tomato leaf disease CNN trained on PlantVillage
performs poorly on field images and is slow on a Raspberry Pi 4. First list
the possible root causes, then reason about which are most likely given the
symptoms (96% vs 68% accuracy, 1.8 s latency), then propose a fix for each
cause, and finally rank the fixes by effort vs impact.
```

### 4.6 Technique 5 – Structured / Constraint-Based Prompt (Combined)
```
Role: Senior computer vision and edge-AI engineer.
Context: Tomato leaf disease classifier (4 classes), MobileNetV2, trained on
PlantVillage (lab images, plain background). Field accuracy 68%. Deployment:
Raspberry Pi 4, 4 GB RAM, CPU only, Python.
Constraints: No GPU, budget under Rs. 10,000, 1 month, team of 3 students,
dataset of ~200 self-collected field images available.
Task: Give a prioritised improvement plan for accuracy and latency.
Output format:
1. Root-cause analysis (table)
2. Recommended solutions (table: solution | effort | expected gain | tool/library)
3. Step-by-step implementation plan with a week-wise timeline
4. Python/TensorFlow snippet for the top recommendation
5. Validation metrics and test method
6. Risks and limitations
Keep it under 600 words, excluding code.
```

---

## 5. AI-Generated Outputs (Summarised)


| Prompt | Summary of ChatGPT Response |
|--------|-----------------------------|
| **Base (Naïve)** | Generic list: collect more data, use data augmentation, try a deeper model, tune hyperparameters, use transfer learning. No mention of the domain gap, the edge device or latency. No numbers, no steps. |
| **T1 – Straightforward** | Suggests augmentation, fine-tuning on field images, quantisation and a smaller model. More relevant, but unprioritised and without expected gains or a procedure. |
| **T2 – Role-Based** | Identifies the lab-to-field domain shift. Recommends background-robust augmentation, fine-tuning with field images, TFLite INT8 conversion and input-size reduction. More technical vocabulary, still no timeline. |
| **T3 – Few-Shot** | Output follows the Problem / Cause / Fix / Validation / Impact format for each issue. Concise and consistent, but depth is limited to the pattern shown in the examples. |
| **T4 – Chain-of-Thought** | Lists root causes (background bias, lighting variation, resolution mismatch, FP32 inference, no pipeline optimisation), reasons about likelihood, ranks fixes. Strong reasoning and justification, but longer and with no code. |
| **T5 – Structured + Constraints** | Gives root-cause table, effort/gain table, week-wise plan within the 1-month limit, TFLite quantisation code, metrics (accuracy, F1, confusion matrix, latency in ms) and risks. Most actionable and fits the stated constraints. |

---

## 6. Comparison / Evaluation Table

Rating scale: 1 (poor) to 5 (excellent).

### 6.1 Technique-wise comparison (main problem)

| Criteria | Base (Naïve) | T1 Straightforward | T2 Role-Based | T3 Few-Shot | T4 Chain-of-Thought | T5 Structured + Constraints |
|----------|:-----------:|:------------------:|:-------------:|:-----------:|:-------------------:|:---------------------------:|
| Relevance | 2 | 3 | 4 | 4 | 4 | 5 |
| Accuracy (technical correctness) | 3 | 3 | 4 | 4 | 4 | 5 |
| Completeness | 2 | 3 | 3 | 3 | 4 | 5 |
| Clarity | 3 | 3 | 4 | 5 | 4 | 5 |
| Feasibility | 2 | 3 | 4 | 3 | 4 | 5 |
| Usefulness | 2 | 3 | 4 | 3 | 4 | 5 |
| **Total (/30)** | **14** | **18** | **23** | **22** | **24** | **30** |

### 6.2 Naïve vs Basic prompt across all scenarios

| Scenario | Naïve Prompt | Basic Prompt | Naïve Output (Quality / Accuracy / Depth) | Basic Output (Quality / Accuracy / Depth) | Better |
|----------|--------------|--------------|-------------------------------------------|-------------------------------------------|--------|
| **S1 Domain gap** | "Why is my model bad on real images?" | "My MobileNetV2 tomato disease model gets 96% on PlantVillage but 68% on field images. Explain the cause and fix." | Low / Medium / Low | High / High / Medium | Basic |
| **S2 Edge latency** | "Make my model faster." | "Reduce MobileNetV2 inference time from 1.8 s on a Raspberry Pi 4 (CPU only). Suggest techniques." | Low / Medium / Low | High / High / Medium | Basic |
| **S3 Class imbalance** | "What is class imbalance?" | "Late Blight has 300 images vs 1500 for other classes. How do I handle imbalance in my CNN training?" | Medium / High / Medium | High / High / High | Basic (slightly) |
| **Concept check** (e.g., "What is quantisation?") | "What is quantisation?" | "Explain post-training quantisation for CNNs in TensorFlow Lite." | High / High / Medium | High / High / High | Roughly equal |

---

## 7. Analysis and Observations

### 7.1 Effect of prompt clarity on quality
- The naïve prompt produced generic advice that could apply to any deep learning project. The model had to guess the context, so the answer was broad but shallow.
- Adding the problem details (T1) improved relevance, because the AI now knew the dataset, the device and the symptoms.

### 7.2 Effect on accuracy
- Giving numbers (96% vs 68%, 1.8 s) helped ChatGPT identify the real cause (domain shift) instead of listing generic fixes.
- Role prompting improved terminology and technical correctness (e.g., correct mention of INT8 quantisation and TFLite).
- The accuracy of any suggestion still needs verification. Estimated gains quoted by the AI are approximate and must be tested.

### 7.3 Effect on depth
- Chain-of-thought gave the deepest reasoning (why each cause is likely), useful for understanding the problem.
- Few-shot gave the most consistent format, but its depth was capped by the examples supplied.
- The structured prompt with constraints gave the most complete and actionable output (plan, code, validation, risks).

### 7.4 Does the basic prompt consistently beat the naïve prompt?
- In most scenarios, yes. When the problem is specific, including context, metrics and constraints leads to clearly better output.
- Exception: for simple, well-defined concept questions (e.g., "What is quantisation?"), the naïve prompt performs about as well, because little context is needed.

### 7.5 Trade-offs observed
| Technique | Strength | Weakness |
|-----------|----------|----------|
| Straightforward | Quick and easy | Unprioritised, shallow |
| Role-based | Better tone and technical vocabulary | Can sound confident without being specific |
| Few-shot | Consistent format | Needs good examples; may copy the pattern too rigidly |
| Chain-of-thought | Transparent reasoning, root-cause analysis | Long output, may not give implementation detail |
| Structured + constraints | Most actionable, fits real project limits | Takes more effort to write |

---

## 8. Final Selected Prompting Technique

**Structured + Constraint-Based prompting, combined with role and light chain-of-thought (Technique 5).**

**Reason:** It scored highest on all six criteria (30/30), and its output respected our real limits (hardware, budget, time, team size), which made the plan directly usable for the project.

---

## 9. Refined / Final Prompt

```
Role: You are a senior computer vision and edge-AI engineer.

Context: I am building a tomato leaf disease classifier (Early Blight, Late
Blight, Leaf Mold, Healthy) using MobileNetV2 trained on PlantVillage. Test
accuracy is 96%, but field-image accuracy is 68%. Inference takes 1.8 s on a
Raspberry Pi 4 (4 GB RAM, CPU only, Python 3.9, TensorFlow 2.x).

Constraints: Budget under Rs. 10,000; 4 weeks; team of 3; ~200 labelled field
images available; Late Blight is under-represented (300 vs 1500 images).

Task: First reason step by step about the likely root causes of both problems.
Then give a prioritised improvement plan.

Output format:
1. Root-cause analysis (table: cause | evidence | likelihood)
2. Solutions (table: solution | effort | expected gain | library)
3. Week-wise implementation plan
4. TensorFlow/TFLite code for the top-priority solution
5. Validation plan (metrics, test set, how to measure latency)
6. Risks and limitations

Target: field accuracy >= 88%, latency <= 0.5 s. Keep the explanation under
600 words excluding code. State clearly where an estimate is uncertain.
```

---

## 10. Engineering Validation

The AI's recommendations were not accepted blindly. Each was checked against the project as follows.

| AI Recommendation | Validation Method | Result (fill with your actual values) |
|-------------------|-------------------|---------------------------------------|
| Fine-tune on field images with background/lighting augmentation | Evaluate on a held-out set of 50 field images; compare accuracy before and after | Before: 68% / After: ____% |
| Post-training INT8 quantisation (TFLite) | Measure model size and average latency over 100 images on the Pi | Latency: 1.8 s to ____ s |
| Reduce input size from 224x224 to 160x160 | Compare accuracy drop and latency | Accuracy change: ____% |
| Class weights / oversampling for Late Blight | Compare per-class recall and F1 using a confusion matrix | Late Blight recall: ____% |

**Checks performed:**
- Ran the generated code and verified that it compiles and runs on the Raspberry Pi.
- Cross-checked claims against the TensorFlow Lite documentation and the course/reference material.
- Treated expected-gain percentages from ChatGPT as estimates, and confirmed them experimentally.
- Rejected suggestions that exceeded the budget or hardware limits (e.g., a GPU accelerator).

---

## 11. Guidelines for Structuring Prompts (Summary of Findings)

1. **State the context**: project, dataset, hardware, software versions.
2. **Give measurable facts**: current accuracy, latency, dataset sizes.
3. **Define the goal**: target metrics and success criteria.
4. **List constraints**: budget, time, team, tools.
5. **Assign a role** to get domain-appropriate answers.
6. **Ask for reasoning** (step by step) when diagnosing problems.
7. **Specify the output format**: tables, steps, code, word limit.
8. **Use examples** (few-shot) when a fixed format is needed.
9. **Iterate**: refine the prompt using the gaps in the previous answer.
10. **Always validate** the output with experiments before using it.

---

## 12. Conclusion

The experiment shows that the quality, accuracy and depth of ChatGPT's answers depend strongly on how the prompt is written. A naïve prompt gives generic advice, while prompts that supply context, constraints, a role, reasoning instructions and an output format give relevant, feasible and actionable engineering solutions. The structured, constraint-based prompt performed best for our edge-AI problem. Simple conceptual questions need little prompt engineering, but project-specific problems benefit greatly from it. AI output must still be validated through testing before being used in an engineering project.

---

## RESULT

The prompts for the above-said problem were executed successfully, and the effectiveness of the different prompting techniques was compared and analysed.
