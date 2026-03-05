# AI Club - Session 2: "How Does AI Learn?"
## Detailed Lesson Plan

---

## 📋 Session Overview

**Duration:** 50 minutes  
**Goal:** Students understand how machine learning works through hands-on training  
**Key Takeaway:** AI learns patterns from examples, just like humans do (but differently)

**Prerequisites:** Session 1 completed (basic AI exposure)

---

## 🎯 Learning Objectives

By the end of this session, students will be able to:
1. Explain how AI learns from examples (training data)
2. Train a machine learning model from scratch
3. Understand the concepts: training, accuracy, overfitting
4. Identify what makes a good vs bad training dataset
5. Debug and improve their own AI model

---

## 📦 Materials Needed

**Tech Setup:**
- [ ] Chromebooks (1 per student ideally, pairs okay)
- [ ] Webcams enabled on all devices
- [ ] Teachable Machine website tested
- [ ] Backup: phone cameras if webcam issues

**Accounts Needed:**
- [ ] None! Teachable Machine works without login

**Physical Materials:**
- [ ] Household objects for training (optional):
  - Coffee mug, water bottle, book, pen, etc.
  - 5-10 different objects per group
- [ ] Printed "AI Training Cards" (see appendix)
- [ ] Sticky notes for reflection

**Digital Resources:**
- [ ] Teachable Machine link: https://teachablemachine.withgoogle.com
- [ ] Student lab handout
- [ ] Competition scoreboard (Google Sheet)

---

## ⏱️ Session Timeline

| Time | Activity | Type |
|------|----------|------|
| 0-5 min | Warm-up: Homework Share | Discussion |
| 5-20 min | Human Neural Network Game | Kinesthetic |
| 20-45 min | Teachable Machine Deep Dive Lab | Hands-on |
| 45-50 min | Reflection & Preview | Discussion |

---

## 📝 Detailed Activity Plans

### **[0-5 min] Warm-Up: Homework Share**

**Setup:**
- Students in circle or at tables
- Display agenda

**Activity:**
```
"Welcome back! Last week's homework: Find AI in the wild.

Quick share (30 seconds each):
- Where did you see AI?
- What was it doing?

[Call on 5-6 students]

[Instructor adds to running list on board: "AI in Our Lives"]

Today's big question: HOW does AI actually learn to do these things?"
```

**Capture Examples on Board:**
- Face ID on phones
- Spotify recommendations
- TikTok algorithm
- Snapchat filters
- YouTube suggestions
- Gaming NPCs

**Transition:**
"All of these AIs had to LEARN how to do their jobs. Today you'll learn exactly how that works by training your own AI from scratch."

---

### **[5-20 min] Human Neural Network Game**

**Goal:** Physically demonstrate how neural networks process information

**Setup:**
- Clear space in room
- 9 students volunteer (or whole class in groups)
- Arrange in 3 rows: 3-3-3 (input layer, hidden layer, output layer)

---

#### **Game Rules:**

**Roles:**
- **Input Neurons (3 students):** Receive signals from environment
- **Hidden Neurons (3 students):** Process signals
- **Output Neurons (3 students):** Make decision

**The Challenge:** Classify images as "Cat" or "Dog"

---

#### **Round 1: Setup the Network**

**Script:**
```
"We're going to BE a neural network that classifies cats vs dogs.

INPUT LAYER (first 3 students):
- Student 1: You detect 'pointy ears' (Yes/No)
- Student 2: You detect 'long tail' (Yes/No)
- Student 3: You detect 'wet nose' (Yes/No)

HIDDEN LAYER (middle 3 students):
- You receive signals from input layer
- If you get 2+ signals, pass it forward
- Else, don't pass it

OUTPUT LAYER (last 3 students):
- Student 1: Vote CAT
- Student 2: Vote DOG  
- Student 3: Vote NOT SURE
- Whichever gets most signals wins!

Let's test it with a cat picture!"
```

**Show Picture of Cat:**
- Pointy ears? → YES (signal sent)
- Long tail? → YES (signal sent)
- Wet nose? → YES (signal sent)

**Hidden layer receives 3 signals → passes forward**
**Output layer receives signals → votes**

**Discuss:** "Did we classify correctly?"

---

#### **Round 2: Introduce Weights**

**Script:**
```
"In real neural networks, some connections are STRONGER than others.

Let's add weights:
- Strong connection = shout when passing signal
- Weak connection = whisper when passing signal

TRAINING: After each image, we adjust weights
- If we got it RIGHT → strengthen connections that helped
- If we got it WRONG → weaken connections that misled us

This is LEARNING!"
```

**Try 3 More Images:**
1. Show dog image → network tries to classify
2. Check if correct
3. Students adjust their "volume" (weights)
4. Repeat

**After 3-4 rounds:**
"Notice how you got better? That's exactly how AI learns!"

---

#### **Round 3: The Trick Question**

**Show picture of CAT with VERY LONG tail:**

**Script:**
```
"Uh oh! Our network might struggle because:
- Long tail is usually a DOG feature
- But this is a CAT with a long tail

This is why AI needs LOTS of examples!
One weird example can confuse it.

This is called OVERFITTING - learning the wrong patterns."
```

---

**Debrief (5 min):**

**Ask students:**
1. "What did you learn by being a neuron?"
2. "How did you 'learn' to classify better?"
3. "What made it hard?"

**Key Concepts to Emphasize:**
- ✅ Neural networks process information in layers
- ✅ Learning = adjusting connections (weights)
- ✅ More examples = better learning
- ✅ Need diverse examples to avoid overfitting

**Transition:**
"Now let's train a REAL AI the same way you just learned!"

---

### **[20-45 min] Teachable Machine Deep Dive Lab**

**Goal:** Train progressively better AI models, understand what makes them work

**Format:** 3 challenges with increasing difficulty

---

#### **CHALLENGE 1: Train a Perfect Classifier (10 min)**

**Setup:**
- Students work individually
- Open Teachable Machine
- Choose "Image Project" → "Standard"

**Instructions to Students:**

```
CHALLENGE 1: Train a classifier that's 100% accurate!

Task: Teach AI to recognize 3 hand gestures:
- Thumbs up 👍
- Peace sign ✌️
- Open palm ✋

Steps:
1. Create 3 classes, name them
2. For EACH class:
   - Hold gesture to camera
   - Click "Hold to Record"
   - Collect 30+ images
   - Move your hand around while recording!
3. Click "Train Model" (wait 30 sec)
4. Test under "Preview"

Goal: Get 100% accuracy on all 3 gestures!

Tips:
- Record from different angles
- Try different distances from camera
- Vary lighting by moving around
```

**Instructor circulates and asks:**
- "How many examples did you collect?"
- "What happens if you test from a weird angle?"
- "Can you trick your model?"

**After 10 min, pause for discussion:**

```
"Raise your hand if you got 100% accuracy!"
[Most should succeed]

"Raise your hand if your model makes mistakes sometimes!"
[Some will]

"What made it accurate?
[Answers: lots of examples, varied examples, clear differences]
```

---

#### **CHALLENGE 2: The Object Recognition Challenge (15 min)**

**Setup:**
- Students in pairs
- Provide 5 different objects per pair (or use items from backpacks)

**Instructions:**

```
CHALLENGE 2: Train AI to recognize 5 different objects!

Objects (examples):
- Water bottle
- Pencil case  
- Book
- Phone
- Shoe

Rules:
1. Create 5 classes
2. Take 20+ images of each object
3. Train the model
4. SWAP with another pair
5. Test if your model works on THEIR objects!

Twist: Your model needs to recognize similar objects 
(not just the exact one you trained on)

Questions to explore:
- Does it recognize a different water bottle?
- Does background matter?
- What if object is upside down?
```

**Expected Outcome:**
- Some models will be very specific (overfit)
- Some will generalize better
- This leads to great discussion!

**Pause at 10 min for mid-challenge discussion:**

```
"Show of hands:
- Who's model works on OTHER objects of same type? (Good!)
- Who's model ONLY works on the exact object? (Overfit!)

What's the difference?
[Answers: variety in training, different backgrounds, angles]

This is a KEY machine learning concept: 
We want models that GENERALIZE, not just memorize!

Keep improving your models!"
```

---

#### **CHALLENGE 3: The Accuracy Competition (15 min)**

**Setup:**
- Display scoreboard on screen
- Competitive format

**Instructions:**

```
CHALLENGE 3: Build the BEST classifier in the room!

Competition Rules:
1. You can classify ANYTHING (gestures, objects, faces, etc.)
2. Must have 3+ classes
3. You have 12 minutes to train
4. At the end, we'll test all models
5. Most accurate model wins!

Scoring:
- 10 tests per model
- 1 point per correct classification
- Highest score wins!

Strategy tips:
- More training data = better (usually)
- Clear differences between classes = easier
- Test while you train!

Ready... GO!
```

**Instructor Role:**
- Start timer
- Walk around giving feedback
- Take notes on clever approaches
- Help struggling students

**Testing Phase (last 5 min):**
1. Each student demonstrates their model
2. Instructor or peers test it 10 times
3. Record score on board
4. Declare winner!

**Example Testing:**
```
"Sarah, show us your model. What does it recognize?
[Sarah: hand gestures - rock, paper, scissors]

Everyone, let's test it!
Test 1: Rock → [Record result]
Test 2: Paper → [Record result]
...
Score: 9/10! Great job!"
```

---

**Debrief Discussion (5 min):**

**Ask the class:**

1. **"What made a model accurate?"**
   Expected answers:
   - Lots of training examples
   - Variety in examples
   - Clear differences between classes
   - Testing and fixing mistakes

2. **"What made a model fail?"**
   Expected answers:
   - Too few examples
   - Similar-looking classes
   - Not testing enough
   - Overfitting to specific examples

3. **"How is this like learning in school?"**
   Expected answers:
   - Practice makes better
   - Learn from mistakes
   - Need variety of examples
   - Testing shows what you know

**Key Concepts to Emphasize:**
```
✅ TRAINING DATA: Examples the AI learns from
✅ ACCURACY: How often the AI is correct
✅ OVERFITTING: Learning too specific (memorizing vs understanding)
✅ GENERALIZATION: Works on new examples, not just training data
✅ ITERATION: Keep improving based on testing
```

---

### **[45-50 min] Reflection & Preview**

**Reflection Activity (3 min):**

**Sticky Note Exit Ticket:**
```
Write on your sticky note:

1. One word: How do you feel about today?
   [excited, confused, proud, etc.]

2. Complete: "AI learns by _______________"
   [collecting examples, finding patterns, etc.]

3. Rate your understanding (1-5 stars): ⭐⭐⭐⭐⭐

Stick it on the board as you leave!
```

---

**Preview Next Session (2 min):**

```
"Today you learned HOW AI learns from examples.

Next week: We're going bigger!
- Build AI that generates TEXT (stories, poems, code!)
- Learn PROMPT ENGINEERING (how to talk to AI)
- Create something actually useful

Homework (optional):
- Train a Teachable Machine model at home
- Export it and share the link on our class Discord
- We'll test each other's models next week!"
```

---

## 🎒 Homework (Optional)

```
TRAIN YOUR OWN MODEL AT HOME

1. Go to teachablemachine.withgoogle.com
2. Train a model to recognize something in your house
   Ideas:
   - Different family members
   - Your pets
   - Foods
   - Your stuff vs your sibling's stuff
   
3. Export your model:
   - Click "Export Model"
   - Choose "Shareable Link"
   - Copy the link
   
4. Share on our class forum/Discord

5. Next week: We'll test each other's models!

Bonus points for:
- Most accurate model
- Most creative model
- Funniest model
```

---

## 📊 Assessment & Success Criteria

**Formative Assessment (during session):**
- ✅ Can students train a model with 90%+ accuracy?
- ✅ Do students understand what makes better training data?
- ✅ Can students explain overfitting in their own words?
- ✅ Are students iterating and improving models?

**Exit Ticket Analysis:**
- Look for understanding of: "examples," "patterns," "training"
- Follow up with students who rated 1-2 stars
- Celebrate students who rated 4-5 stars

**This session was successful if:**
1. ✅ 90% of students trained a working model
2. ✅ Students can explain "AI learns from examples"
3. ✅ Students understand accuracy and testing
4. ✅ Students are iterating to improve (not giving up)
5. ✅ Energy and engagement are high

---

## 🔧 Troubleshooting Guide

**Problem: Webcam not working**
- Solution: Use phone camera, share screen
- Backup: Use pre-made Teachable Machine models for testing

**Problem: Model won't train (takes forever)**
- Cause: Too many images or slow device
- Solution: Reduce to 20 images per class, close other tabs

**Problem: Model is always wrong**
- Cause: Classes too similar, or not enough examples
- Solution: Coach student to make classes more distinct

**Problem: Students frustrated with low accuracy**
- Solution: Normalize it! "AI fails a lot at first, just like you learning something new. Keep trying!"

**Problem: Some students finish way early**
- Extension 1: "Can you train a model with 10 classes?"
- Extension 2: "Can you export and test on a friend's device?"
- Extension 3: "Help a classmate improve their model"

**Problem: Human Neural Network game is chaotic**
- Simplify: Just use input and output (skip hidden layer)
- Alternative: Demo with just 3 students while others watch

---

## 🎯 Differentiation Strategies

**For Advanced Students:**
- Challenge: Train a model with 10+ classes
- Export the model and embed in a webpage (code provided)
- Experiment with different types (image, audio, pose)
- Try to deliberately create overfitting, then fix it

**For Struggling Students:**
- Simplify: Just 2 classes instead of 3+
- Provide clearer objects (very different from each other)
- Pair with stronger student
- More instructor support during training

**For Students with Disabilities:**
- Mobility: Use voice or object recognition instead of gestures
- Visual: Use audio model instead of image model
- Processing: More time, simpler challenges
- Setup buddy system

---

## 📚 Additional Resources

**For Deeper Understanding:**
- 3Blue1Brown Neural Networks: https://youtu.be/aircAruvnKk (for advanced students)
- Teachable Machine FAQ: https://teachablemachine.withgoogle.com/faq
- Google ML Crash Course: https://developers.google.com/machine-learning/crash-course

**Extension Activities:**
- Build a pose classifier (full body movements)
- Build an audio classifier (different sounds/voices)
- Export model and use in Scratch or p5.js

---

## 🎨 Variations & Extensions

**If You Have Extra Time:**
1. **Model Swap Challenge:**
   - Export models, share links
   - Test each other's models
   - Vote on best model

2. **Real-World Application Brainstorm:**
   - "Where could this be used?"
   - Medical diagnosis (X-ray classification)
   - Quality control in factories
   - Wildlife monitoring
   - Accessibility tools

3. **Ethics Discussion:**
   - "What if training data is biased?"
   - "What if AI model makes mistakes on medical diagnoses?"
   - Brief intro to fairness in ML

**If You're Short on Time:**
- Cut Human Neural Network game to 10 min
- Do only Challenge 1 and Challenge 3
- Skip competition scoring, just demo best models

---

## 📝 Connections to Future Sessions

**This session builds foundation for:**
- **Session 5-6:** Training ML models in Google Colab (same concepts, more power)
- **Session 7:** Computer vision (image classification at scale)
- **Session 10-14:** Understanding how ChatGPT learns (same principles, different data)

**Key concepts students should retain:**
- AI needs examples to learn (training data)
- More diverse examples = better generalization
- Testing is crucial
- Iteration improves models

---

## 📎 Appendix A: Human Neural Network Game Cards

**Print these and laminate for reuse:**

```
┌─────────────────────────┐
│   INPUT NEURON #1       │
│                         │
│   YOU DETECT:           │
│   POINTY EARS           │
│                         │
│   If YES → Send signal  │
│   If NO → Stay quiet    │
└─────────────────────────┘

┌─────────────────────────┐
│   INPUT NEURON #2       │
│                         │
│   YOU DETECT:           │
│   LONG TAIL             │
│                         │
│   If YES → Send signal  │
│   If NO → Stay quiet    │
└─────────────────────────┘

[Continue for all 9 neurons...]
```

---

## 📎 Appendix B: Competition Scoreboard Template

```
TEACHABLE MACHINE ACCURACY COMPETITION

Name         | Classes            | Score | Notes
-------------|--------------------| ------|-------
Sarah        | Rock/Paper/Scissors| 9/10  | ⭐
Mike         | Fruits (3 types)   | 7/10  |
Ashley       | Hand gestures      | 10/10 | 🏆
...

WINNER: [Name] with [Score]!
```

---

## 📎 Appendix C: Lab Assessment Rubric

**For each student:**

| Criteria | Developing (1) | Proficient (2) | Advanced (3) |
|----------|---------------|----------------|--------------|
| **Model Training** | Trained with <20 images/class | 20-30 images/class | 30+ images, varied |
| **Accuracy** | <70% accurate | 70-90% accurate | 90%+ accurate |
| **Understanding** | Can't explain how it works | Explains "learns from examples" | Explains training, overfitting, accuracy |
| **Iteration** | Didn't improve model | Improved after testing | Multiple iterations, strategic |
| **Creativity** | Basic classes | Interesting application | Novel/clever use case |

---

**END OF SESSION 2 LESSON PLAN**

*Next: Session 3 - "The AI Revolution - Where Is This Going?"*
