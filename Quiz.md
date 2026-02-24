A quiz is a Storybook+ page type supporting multiple quiz formats:

- [Multiple choice (including true/false)](#multiple-choice-single-answer)
- [Multiple choice with multiple answers](#multiple-choice-multiple-answers)
- [Fill-in-the-blank](#fill-in-the-blank)
- [Short answer](#short-answer)

## Multiple Choice (single answer)

Uses `<multipleChoiceSingle>`.

Elements/attributes:
- `<question>` – the question
  - optional `image=""` attribute
  - optional `audio=""` attribute
- `<choices>` – holds answer choices
  - optional `random="yes"` to randomize answer order
- `<answer>` – one answer choice
  - optional `image=""`
  - optional `audio=""`
  - `correct="yes"` marks the correct answer
  - `<value>` – answer text (also used as alt text if answer is an image)
  - `<feedback>` – feedback for selected answer

Example:

```xml
<page type="quiz" title="Question 1">
  <multipleChoiceSingle>
    <question image="" audio="">
      <![CDATA[<p>Should you burn the butter or not?</p>]]>
    </question>
    <choices random="">
      <answer image="" audio="">
        <value>Yes</value>
        <feedback>Sorry, I misspoke. Don't burn the butter</feedback>
      </answer>
      <answer image="" audio="" correct="yes">
        <value>No</value>
        <feedback>That's right, we don't want burnt butter</feedback>
      </answer>
      <answer image="" audio="">
        <value>It depends on personal taste</value>
        <feedback>I don't think you should burn the butter</feedback>
      </answer>
    </choices>
  </multipleChoiceSingle>
</page>
```

## Multiple Choice (multiple answers)

Uses `<multipleChoiceMultiple>`.

Differences vs single-answer:

- `<answer>` entries do not include <feedback>
- After `</choices>`, add:
  - `<correctFeedback>` – when user selects all correct answers
  - `<incorrectFeedback>` – when user selects incorrect/incomplete answers

Example:

```xml
<page type="quiz" title="Question 1">
  <multipleChoiceMultiple>
    <question image="" audio="">What are the colors of the American flag?</question>
    <choices random="">
      <answer image="" audio="">
        <value>Green</value>
      </answer>
      <answer image="" audio="" correct="yes">
        <value>Blue</value>
      </answer>
      <answer image="" audio="" correct="yes">
        <value>Red</value>
      </answer>
      <answer image="" audio="">
        <value>Orange</value>
      </answer>
      <answer image="" audio="" correct="yes">
        <value>White</value>
      </answer>
    </choices>
    <correctFeedback>That's right!</correctFeedback>
    <incorrectFeedback>No worries...</incorrectFeedback>
  </multipleChoiceMultiple>
</page>
```

## Fill-in-the-Blank

Uses `<fillInTheBlank>`.

Elements:

- `<question>` – the question
- `<answer>` – the correct answer
- `<correctFeedback>` (optional)
- `<incorrectFeedback>` (optional)

Example:

```xml
<page type="quiz" title="Fill-in-the-Blank">
  <fillInTheBlank>
    <question>256, 128, 64, 32, 16, ... what comes next?</question>
    <answer>8</answer>
    <correctFeedback>That's right! The next number can be determined...</correctFeedback>
    <incorrectFeedback>No worries. Math is hard!</incorrectFeedback>
  </fillInTheBlank>
</page>
```

## Short Answer

Uses `<shortAnswer>`.

Notes:

- The `<answer>` tag is not supported for this type.
- Feedback is shown regardless of correctness.

Elements:

- `<question>`
- `<feedback>`

Example:

```xml
<page type="quiz" title="Short Answer">
  <shortAnswer>
    <question>What are your main takeaways from this presentation?</question>
    <feedback>I was hoping you would be surprised to hear how...</feedback>
  </shortAnswer>
</page>
```