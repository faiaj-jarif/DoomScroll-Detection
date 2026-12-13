# Time2Stop: Adaptive and Explainable Human-AI Loop for Smartphone Overuse Intervention (CHI '24)

## Problem & Goal
- **Problem:** Most phone-overuse apps use fixed, manual rules (such as daily timers or blocking on launch) that ignore changing user context and habits.
- **Goal:** Build *Time2Stop*, an Android + cloud AI system that predicts overuse in real time, triggers a 12-digit typing prompt with simple AI explanations, and adapts daily using user feedback.

## Ground Truth (Labels)
- Binary self-reported labels (**Overuse** vs. **Not Overuse**) collected in real time by asking users to *Agree* or *Disagree* with: *"I think it is better for me not to use [AppName] now."*
- **Initial training (2 weeks):** Prompts popped up on app entry, exit, and every 10 minutes during use (an optional end-of-day review was rarely used, ~3%).
- **Ongoing updates (4 weeks):** Optional *Agree/Disagree* feedback built directly into the intervention pop-up.

## Features (Inputs)
Five passive sensing categories collected via the AWARE framework and Android's `AccessibilityService` API:
- **Phone & App Usage:** Unlock count/duration, battery drain/charge, app visits/time spent, notifications, and UI events (scrolling, clicking, focusing, window changes).
- **Activity:** Moving vs. stationary duration and ambient light (lux).
- **Social Context:** SMS patterns and nearby Bluetooth devices (calls were dropped due to low usage).
- **Location:** Place type, time at home/frequent spots, travel distance, and Wi-Fi scans.
- **Time:** Time of day (e.g., nighttime).
- **Most important predictors:** Unlock duration, travel distance/movement ratio, and nighttime.

## Model & Adaptation
- **Model:** Personalized **Random Forest** with SMOTE up-sampling (to handle imbalanced data: 37.8% overuse), chosen over NB, LR, SVM, DT, and KNN (best F1 score: **66.7%**). Initial training weighted the user's own data at `1.0` and other users' data at `0.1`.
- **Inference & Explanations:** Runs on a cloud server upon app launch and every 5 minutes during use (with a 10-minute cooldown). Uses **SHAP** to show the top 3 feature categories as icons (tap for details).
- **Adaptation:** Retrained **nightly** (12 AM–1 AM) with new user feedback using linear recency decay (newest day = `1.0`, decreasing every half-week down to `0.5`) so recent habits carry more weight.

## Evaluation & Metrics
- **Study:** 8-week field study with **71 Android users** (ages 18–27, high addiction scores) rotating 4 daily modes: *Control* (random), *Personalized* (static ML), *Adaptive without Explanations*, and *Adaptive with Explanations* (full Time2Stop).
- **Intervention Accuracy** (% of pop-ups users agreed with): Full Time2Stop beat Control by **97.5%** and Adaptive without explanations by **53.8%**.
- **Intervention Receptivity** (% of times users quit the app): Full Time2Stop beat Control by **39.6%** and Adaptive without explanations by **11.4%**, improving over time.
- **App Visit Frequency:** Dropped by **8.9%** (Adaptive without explanations, significant) and **7.0%** (with explanations, marginally significant) vs. baseline.
- **App Usage Duration:** Dropped slightly (~8–10%), but was **not statistically significant** (*p* = 0.62).
- **User Ratings:** Surveys and interviews favored the adaptive versions for timing accuracy, effectiveness, and trust.

## Limitations
- **No behavior-specific patterns:** Treated "overuse" broadly and did not separate specific habits like doomscrolling, social media bingeing, or gaming.
- **Subjective labels & cold-start:** No objective ground truth; relies on user self-reports (which can be biased or skipped) and requires 2 weeks of upfront labeling.
- **Moderate accuracy & static features:** Base model only reached 66.7% F1; features stayed fixed after week 2; did not explore deep learning, reinforcement learning, or LLMs.
- **Mixed impact of explanations:** Explanations helped users quit in the moment, but did not reduce overall app visits/time better than having no explanations (some users found them too vague).
- **Narrow sample & study design:** Limited to 71 college-aged users; daily mode-switching prevented testing long-term effects; midnight updates clashed with student sleep schedules.
- **Privacy & intervention limits:** Centralized cloud storage raises privacy risks, and only one intervention style (digit typing) was tested.