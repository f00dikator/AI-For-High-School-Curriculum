# AI Club - Session 2: Student Lab Handout
## "How Does AI Learn?"

**Your Name:** _________________________  **Date:** __________

---

## 🎯 Today's Mission
Understand how AI learns from examples by training your own machine learning models!

---

## 🧠 WARM-UP: AI in the Wild

**Last week's homework - share what you found:**

Where I saw AI: ________________________________________________________

What it was doing: _____________________________________________________

---

## 🎮 ACTIVITY 1: Human Neural Network Game

**You ARE a neural network!**

**My role:** ☐ Input Neuron  ☐ Hidden Neuron  ☐ Output Neuron

**What I learned from being a neuron:**

1. How do neural networks process information?
_______________________________________________________________________

2. How did we "learn" to classify better over time?
_______________________________________________________________________

3. What made it hard to classify correctly?
_______________________________________________________________________

**Key concepts (fill in the blanks):**

- Neural networks process information in _________________ (layers)
- Learning = adjusting _________________ (connections/weights)
- We need _________________ examples to learn well (lots of / diverse)

---

## 🤖 LAB: TEACHABLE MACHINE CHALLENGES

### **CHALLENGE 1: Train a Perfect Classifier** (10 min)

**Goal:** Train a model with 100% accuracy!

**Task:** Teach AI to recognize 3 hand gestures

**Your 3 classes:**
1. _________________________ (e.g., thumbs up)
2. _________________________ (e.g., peace sign)
3. _________________________ (e.g., open palm)

**Training Process:**

| Class | # of Images Collected | Different Angles? | Different Distances? |
|-------|----------------------|-------------------|---------------------|
| 1     |                      | ☐ Yes ☐ No        | ☐ Yes ☐ No          |
| 2     |                      | ☐ Yes ☐ No        | ☐ Yes ☐ No          |
| 3     |                      | ☐ Yes ☐ No        | ☐ Yes ☐ No          |

**Training Results:**
- Click "Train Model" - how long did it take? _______ seconds
- Model trained? ☐ Yes ☐ No

**Testing Results:**

Test your model 10 times. Mark each result:

| Test # | Gesture Shown | Prediction | ✓ or ✗ |
|--------|---------------|------------|--------|
| 1      |               |            |        |
| 2      |               |            |        |
| 3      |               |            |        |
| 4      |               |            |        |
| 5      |               |            |        |
| 6      |               |            |        |
| 7      |               |            |        |
| 8      |               |            |        |
| 9      |               |            |        |
| 10     |               |            |        |

**Accuracy:** _______ / 10 = _______ %

**Reflection:**
- Did you achieve 100% accuracy? ☐ Yes ☐ No
- If not, what could you improve?
_______________________________________________________________________

**Can you trick your model?**
- Try a gesture it hasn't seen: _______________________________________
- What happened? _____________________________________________________

---

### **CHALLENGE 2: Object Recognition Challenge** (15 min)

**Goal:** Train AI to recognize 5 different objects, then test on NEW objects!

**Partner:** _________________________

**Your 5 objects:**
1. _________________________
2. _________________________
3. _________________________
4. _________________________
5. _________________________

**Training Process:**

| Object | # Images | Variety (angles/lighting/backgrounds)? |
|--------|----------|----------------------------------------|
| 1      |          | ☐ High ☐ Medium ☐ Low                 |
| 2      |          | ☐ High ☐ Medium ☐ Low                 |
| 3      |          | ☐ High ☐ Medium ☐ Low                 |
| 4      |          | ☐ High ☐ Medium ☐ Low                 |
| 5      |          | ☐ High ☐ Medium ☐ Low                 |

**Testing Phase 1: Your own objects**

Accuracy on YOUR objects: _______ / 10 = _______ %

**Testing Phase 2: Partner's similar objects**

Partner's name: _________________________

| Test | Object Type | Correct? | Notes |
|------|-------------|----------|-------|
| 1    |             | ☐ Yes ☐ No |     |
| 2    |             | ☐ Yes ☐ No |     |
| 3    |             | ☐ Yes ☐ No |     |
| 4    |             | ☐ Yes ☐ No |     |
| 5    |             | ☐ Yes ☐ No |     |

Accuracy on SIMILAR objects: _______ / 5 = _______ %

**Analysis:**

Did your model GENERALIZE (work on new objects)? ☐ Yes ☐ No ☐ Somewhat

**If NO, what went wrong?**
☐ Not enough training images
☐ All training images too similar (same background, angle, etc.)
☐ Classes too similar to each other
☐ Other: ____________________________________________________________

**How could you improve it?**
_______________________________________________________________________
_______________________________________________________________________

**Key Learning:**
- Models that work on new examples = _________________ (generalize)
- Models that only work on exact training examples = _________________ (overfit)

---

### **CHALLENGE 3: Accuracy Competition** (15 min)

**Goal:** Build the BEST classifier in the room!

**Your Strategy:**

What will you classify? (be creative!)
_______________________________________________________________________

Why did you choose this? _______________________________________________

**Your classes:**
1. _________________________
2. _________________________
3. _________________________
4. _________________________ (optional)
5. _________________________ (optional)

**Training Stats:**

| Class | # Images | Time Spent | Quality (1-5) |
|-------|----------|------------|---------------|
| 1     |          |            | ☆☆☆☆☆         |
| 2     |          |            | ☆☆☆☆☆         |
| 3     |          |            | ☆☆☆☆☆         |
| 4     |          |            | ☆☆☆☆☆         |
| 5     |          |            | ☆☆☆☆☆         |

**While training, did you:**
- ☐ Test frequently and fix mistakes
- ☐ Add more examples when accuracy was low
- ☐ Make sure classes were clearly different
- ☐ Use varied backgrounds and angles

**Competition Results:**

Your final score: _______ / 10 = _______ %

Class ranking: _______ out of _______ students

**Winner's approach (what did they do well?):**
_______________________________________________________________________
_______________________________________________________________________

---

## 🧠 KEY CONCEPTS LEARNED TODAY

**Fill in the blanks with these words:**
*training data, accuracy, overfitting, generalization, patterns, examples, testing*

1. AI learns by finding _________________ in _________________ (examples).

2. The examples we give AI are called _________________ .

3. _________________ tells us how often our model is correct.

4. A model that works on new examples has good _________________ .

5. A model that only works on training data is _________________ .

6. _________________ our model helps us find and fix mistakes.

---

## 📊 WHAT MAKES A GOOD AI MODEL?

Based on today's labs, rank these factors (1 = most important, 5 = least important):

_____ Lots of training examples
_____ Variety in training examples (angles, lighting, backgrounds)
_____ Clear differences between classes
_____ Testing frequently during training
_____ Time spent training (more time = better)

**Explain your #1 choice:**
_______________________________________________________________________

---

## 🎯 REAL-WORLD CONNECTIONS

**Where could the models you built today be used in real life?**

**Example:** Object recognition → Quality control in factories, identifying defective products

**Your ideas:**

1. _____________________________________________________________________

2. _____________________________________________________________________

3. _____________________________________________________________________

---

## 🤔 REFLECTION QUESTIONS

**1. What surprised you most about training AI?**
_______________________________________________________________________
_______________________________________________________________________

**2. What was harder than you expected?**
_______________________________________________________________________
_______________________________________________________________________

**3. If you could train AI to recognize anything, what would it be?**
_______________________________________________________________________
_______________________________________________________________________

**4. On a scale of 1-5, how well do you understand "how AI learns"?**
☐ 1 (Not at all)  ☐ 2  ☐ 3  ☐ 4  ☐ 5 (Very well!)

**5. Complete this sentence:**
"AI learns by ___________________________________________________________"

---

## 📱 HOMEWORK (Optional)

### **TRAIN YOUR OWN MODEL AT HOME**

**Challenge:** Build a Teachable Machine model at home and share it!

**Steps:**
1. Go to https://teachablemachine.withgoogle.com
2. Train a model to recognize something in your house
   
**Ideas:**
- Different family members (with permission!)
- Your pets
- Foods in your kitchen
- Your room vs sibling's room
- Different plants
- Books vs magazines vs notebooks

3. Make it accurate (test it!)
4. Export your model:
   - Click "Export Model"
   - Choose "Shareable Link"
   - Copy the link
5. Share on class Discord/Google Classroom

**What I trained:** ____________________________________________________

**My model's accuracy:** _______ %

**Shareable link:** ____________________________________________________

**Next week:** We'll test each other's models!

**Bonus points for:**
- 🏆 Most accurate model (95%+)
- 🎨 Most creative model
- 😂 Funniest model
- 🤓 Most useful model

---

## 💡 TIPS FOR BETTER MODELS

**Based on what you learned today:**

✅ **DO:**
- Collect 30+ images per class
- Vary angles, distances, lighting
- Make classes clearly different
- Test frequently
- Add more examples when accuracy is low

❌ **DON'T:**
- Use too few examples (less than 20)
- Keep everything the same (same angle, background)
- Make classes too similar
- Train without testing
- Give up when accuracy is low!

---

## 🌐 USEFUL RESOURCES

**Teachable Machine:**
- Website: https://teachablemachine.withgoogle.com
- FAQ: https://teachablemachine.withgoogle.com/faq
- Example projects: https://teachablemachine.withgoogle.com/train

**Want to learn more?**
- Video: "But what is a neural network?" by 3Blue1Brown
  (Search on YouTube - great visual explanation!)

---

## ⭐ EXIT TICKET

**Before you leave, write on a sticky note:**

1. **One word:** How do you feel about today?
   (excited, confused, proud, accomplished, etc.)

2. **Complete:** "AI learns by _______________________________"

3. **Rate your understanding:** ☆ ☆ ☆ ☆ ☆ (circle stars)

**Stick it on the board on your way out!**

---

## 🎉 ACHIEVEMENTS UNLOCKED TODAY

Check off what you accomplished:

- ☐ Trained my first AI model
- ☐ Achieved 90%+ accuracy
- ☐ Understood overfitting vs generalization  
- ☐ Debugged and improved a model
- ☐ Helped a classmate
- ☐ Won the competition (or came close!)
- ☐ Had fun with AI! 🚀

**Great job today! See you next week!**

---

*AI Club · Session 2 · Student Handout · v1.0*
