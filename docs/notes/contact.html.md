---
id: 0z9dsgptsfe2wb8ufpr1k94
title: Contact Notes
desc: ""
updated: 1771711781701
created: 1771000388070
---

# Challeneges

### **Challenge 1**

### **Plan 1**

**Implementation:** Add a “Topic” dropdown to contact.html with at least 4 options
(example: General Question, Bug Report, Feature Idea, Career Advice).

**Predictions:** Will need a `<select>` labeled "Topic" With four `<options>` to get deisred results.

**Risk:** None

**Progress:** <mark>Done</mark>

## **Design Blueprint:**

1.  **Purpose of feature:** To give users more precise options when giving feedback.
2.  **User behavior expectations:** Users will get the help they've specifed.

---

### **Plan 2**

**Implementation:** Make the first option a placeholder-style prompt like “Select a topic” that cannot be submitted as a real choice.

**Predictions:** Add a placeholder inside an `<option>`.

**Risk:** If the placeholder inside `<option>` doesn't work, it will need to be inside `<input>`

**Progress:** <mark>Done</mark>

## **Design Blueprint:**

1.  **Purpose of feature:** To give examples to users
2.  **User behavior expectations:** They'll notice where to input data

---

### **Plan 3**

**Implementation:** Add basic form validation:
firstName, email, and message must be required.

**Predictions:** Add required on all important `<input>`'s

**Risk:** None

**progress:** <mark>Done</mark>

## **Design Blueprint:**

1.  **Purpose of feature:** Form validation
2.  **User behavior expectations:** Enter is all required fields

---

### **Plan 4**

**Implementation:** Add a small helper text under message like “Minimum 20 characters”.
Style the helper text so it is visually subtle but readable.
Stretch goal:

**Predictions:** I'll be adding a `<small>` under the textarea and then styling the element in css.

**Risk:** None

**progress:** <mark>Done</mark>

## **Design Blueprint:**

1.  **Purpose of feature:** To give users important information on how many words to use.
2.  **User behavior expectations:** To give precice feedbaack.

---

### **Plan 5**

**Implementation:** <mark>(bonus)</mark> Add :focus styles to inputs/textarea/select so keyboard users can clearly see where they are.

**Predictions:** I'll be adding a pseudo class of `:focus` to the grouped inputs, textareas, and select using CSS.

**Risk:** None

**Progress:** <mark>Done</mark>

## **Design Blueprint:**

1.  **Purpose of feature:** For better accessiibility and UX exprienece
2.  **User behavior expectations:** A better website experience.

---

## **BUGS** <small>(after challenege)</small>

1. contact.html (line 90) has an unclosed `<input>` inside the otherText label, which can break form parsing for everything after it. <mark>Done</mark>

2. contact.html (line 69) uses for="findUs" but there is no element with id="findUs"; same pattern appears in this radio block. for should map to a real id.<mark>Done</mark>

3. contact.html (line 92) sets the text field name="findUs" (same as radios). That mixes two different data types into one field name on submit.<mark>Done</mark>

4. contact.html (line 54) + contact.html (line 58): your placeholder option is good, but the `<select>` itself is not required, so “must choose topic” is not enforced by browser validation.<mark>Done</mark>

5. styles.css (line 259) selector logic is off: input, textarea, select:focus applies the style to all input and all textarea all the time, and only focused select.<mark>NOT DONE!</mark>

### Conceptual Questions

- **Why does reusing the same name across radio + text input make backend data handling ambiguous?**
  - I realized that the id is supposed to link with the label, not all labels can share the same id. The names should all share the same name if linked. I was treating name as value which should not have been done and can confuse backend data. I'm still unsure about the text input part of the question.

- **What does the browser do when markup is malformed in the middle of a form?**
  - Browser tries to “repair” broken HTML automatically.
    That repair is guesswork, so structure can shift: fields may end up nested wrong, ignored, or submitted unexpectedly.
    Result: validation and form submission can act weird even if page “looks okay.”
- **In your focus rule, how does comma grouping change which elements get styled?**

  input, textarea, select:focus is read as:
  - all input
  - all textarea
  - only focused select

- **If screen width is 320px, what in your form sizing rules protects layout, and what could still overflow?**

  Your min-width: 300px helps prevent form collapse.
  But overflow can still happen from fixed-like constraints:

- padding added on top of width
- textarea cols="59" can force wider content behavior

  So “protected from shrinking” is not the same as “guaranteed no overflow.”

---

## Thoughts on challenge

- **What surprised me:** What surprised me the most was how I did not know the syntax to make a placeholder of the `<select>` attribute.

- **What broke first:** The select inplemantation

- **What rule or behavior did I discover:**
  that disable means you cannot select it, selected means it's the first to be seen, and hidden makes it not accessable when clicking other options. Maxlength for `<textarea>` and the element `<small>`.

- **Could I explain this to someone else:** Yes, The implementations that I made were all for the user experience. Plan 1 i simply added topics using the select and options elements. plan 2 was making a placeholder for the select element by incorporating 3 attributes to the first option. plan 3 was validing all important inputs, plan 4 was adding a warning to the textarea by using small and maxlength, plan 5 using css adding a :focus and border-color to the inputs, select, and textarea

---

---

---

**Challenge 2**

### **Plan 1**

**Implementation:**

Focus Upgrade **(search this one up).**

- Replace your grouped :focus rule with :focus-visible.
- Keep a clear, high-contrast indicator.

**Predictions:** replace :focus with :focus-visible

**Risk:** none

**Progress:**<mark>Done</mark>

## **Design Blueprint**

1.  **Purpose of feature:** to make :focus only visible on keyboard and not mouse users
2.  **User behavior expectations:** a better UX experience

---

### **Plan 2**

**Implementation:**

Keyboard-Only Pass

- Navigate your whole contact.html form using only Tab/Shift+Tab.
- Fix any control where focus is hard to see.

**Predictions:** See whatever needs to be fixed

**Risk:** Broken elements or complex fixes

**Progress:** <mark>Done</mark>

## **Design Blueprint**

1.  **Purpose of feature:** to fix where focus needs to be more visible
2.  **User behavior expectations:** better ux experience

---

### **Plan 3**

**Implementation:**

Constraint Challenge (no Flexbox, no media queries)

- Improve form spacing rhythm using only margin/padding/width/max-width/min-width.
- Goal: cleaner visual grouping of fields.

**Predictions:** remove unnesscessary properties from css in forms to keep spacing cleaner

**Risk:** resizing the whole webpage

**Progress:** <mark>Done</mark>

## **Design Blueprint**

1.  **Purpose of feature:** Cleaner code
2.  **User behavior expectations:** none

---

### **Plan 4**

**Implementation:**

Validation UX

- Add helper text for email format and topic requirement.
- Keep helper text subtle and readable.

**Predictions:** Add required for topics and a `<small>` in email

**Risk:** A more complex method for adding helper text

**Progress:** <mark>Done</mark>

## **Design Blueprint**

1.  **Purpose of feature:** Better acessibility
2.  **User behavior expectations:** Help users to know what's important

---

### **Plan 5**

**Implementation:**

Rebuild the topic `<select>` placeholder behavior from scratch:

- placeholder option
- cannot be selected as valid submission
- browser validation enforces real choice

**Predictions:** For placeholder recreate the first option and "disable" it, keep it "selected" & finally require it.

**Risk:** none, or i forget my work

**Progress:** <mark>Done</mark>

## **Design Blueprint:**

1.  **Purpose of feature:** N/A
2.  **User behavior expectations:** N/A

---

**Implementation:** Remove "col" in `<textarea>` and style it in CSS

**Predictions:** I need to call textarea and make the width a percentage

**Risk:** Textarea becomes too big or small or just doesn't work, so i'll need to find a work around. Or this doesn't fix my problem of overflow.

**Progress:** <mark>Done</mark>

## **Design Blueprint**

1.  **Purpose of feature:** for mobile users to have a cohesive deisgn
2.  **User behavior expectations:** To have a good user expereince

---

## Thoughts on challenge

- **What surprised me?** That all the labels weren't being styled as stated in CSS, so i had to create a class for the select label to style it.
- **What broke first?** width % being cut from a mobile view, so I used pixels instead.
- **What rule or behavior did I discover?** that min-width wasnt' used properly and that I could create a more responsive website without it. Also trying to style the email helper text, i was over complicating it doing `label input[type="email"] > small` which was so incorrect, small isn't even a child of the input. So just calling the small text by the id fixed my problem easily.
- **Could I explain this to someone else?** Yes i can

---

## Concept Drill <small>(answer in your notes)</small>

**What is the practical difference between :focus and :focus-visible?**
Simply a keyboard to mouse difference

- **When would :focus still be preferable?**
  I'm unsure

- **Why is visible focus an accessibility requirement, not just styling preference?**
  Because there are all different kinds of people who uses websites and they all have different styles of navigating, so making elements inclusive becomes paramount.

---

---

---

**Challenge 3**

### **Plan 1**

**Implementation:** Build one reusable .site-header layout with Flexbox

- Goal: logo/title on left, nav on right, wraps cleanly on small screens.
- Constraint: no media queries.

**Predictions:** I will have to play around with flexbox to get these results, i am not too comfortable with them yet to make a solid prodiction.

**Risk:** EVERYTHING!

**Progress:** <mark>Done</mark>

## **Design Blueprint:**

1.  **Purpose of feature:** Optimizing my code with flexbox and creating a more user friendly experience
2.  **User behavior expectations:** Visuals

---

### **Plan 2**

**Implementation:** Build a “card row” section in index.html (3 cards).

- Goal: equal-height cards with consistent spacing.
- Constraint: only display, gap, flex, align, justify.

**Predictions:** I may have to create a div to amke cards, but i am super unsure. I will just be trying things

**Risk:** website breaks

**Progress:**

## **Design Blueprint:**

1.  **Purpose of feature:** To create cards for each section
2.  **User behavior expectations:** better website experience

---

### **Plan 3**

**Implementation:** Box-model drill.

- Pick one component and explain final rendered width from: content + padding + border.
- Compare behavior with and without border-box.

**Predictions:** A/B testing box-sizing

**Risk:** Nothing

**Progress:**

## **Design Blueprint:**

1.  **Purpose of feature:** Comparisons
2.  **User behavior expectations:** N/A

---

### **Plan 4**

**Implementation:** Introduce a minimal CSS reset.

- Focus only on: box-sizing, body margin reset, image max-width, form font inheritance.
- Then document what changed and why.

**Predictions:** I will try to reset the body of contact.html

**Risk:** mis-alignment

**Progress:**

## **Design Blueprint:**

1.  **Purpose of feature:** N/A
2.  **User behavior expectations:** N/A

---

### **Plan 5**

**Implementation:** (memory rebuild in 24–48h)

- Rebuild your focus styles and topic select behavior from scratch without looking.

**Predictions:** N/A

**Risk:** N/A

**Progress:** N/A

## **Design Blueprint:**

1.  **Purpose of feature:** N/A
2.  **User behavior expectations:** N/A
