
# Interactions

## Multipe choice

```masteryls
{"id":"a3b2a9f8-25e3-4ca4-8cca-42f3eb20537d", "title":"Multiple choice", "type":"multiple-choice" }
A **multiple select** question can have multiple answers. Incorrect selections count against correct ones when calculating the correct percentage.
- [ ] This is **not** the right answer
  You might consider a different answer
- [ ] This is **not** the right answer
  Nope not this one
- [x] The right answer
  Good job!
- [ ] This is **not** the right answer
  Try again
```

## Multiple select

```masteryls
{"id":"a3b2a9f8-25e3-4ca4-8cca-42f3eb20537e", "title":"Multiple select", "type":"multiple-select" }
A **multiple select** question can have multiple answers. Incorrect selections count against correct ones when calculating the correct percentage.

- [ ] This is **not** the right answer
  Not good
- [x] This is _the_ right answer
  This is good
- [ ] This is **not** the right answer
  Not good
- [x] Another right answer. This one will ask AI for the response. If you only select it.
- [ ] This is **not** the right answer
  Not good
```

## The learner becomes the teacher

```masteryls
{"id":"b1de730b-9331-4e2f-8c7b-b8ff66a51a06", "title":"Teaching", "type":"teaching" }
Help me understand the **Socratic method**.
```


```masteryls
{"id":"f1de730b-9331-4e2f-8c7b-b8ff66a51a06", "title":"Teaching", "type":"teaching" }
I don't understand how certificate authorities work. 
```

## Likert

Show staff results

```masteryls
{"id":"ef1f9d20-99b5-4adc-ab98-3a6536234103", "title":"Team Pulse (Editor Results)", "type":"likert", "showResults":"editor", "required":"false"}
How are you feeling about the following.

**Note:** _Only an editor can see the results_

Scale: 😄|🙂|😐|🙁|😢

| id | statement |
|----|-----------|
| communication | My team communicated effectively this week. |
| support | I felt supported when I got stuck. |
| ownership | I took ownership of my assigned tasks. |
```

Show everyone results

```masteryls
{"id":"af6b1470-6384-45f8-a13a-045b9278f6a3", "title":"Lesson Reflection", "type":"likert", "showResults":"always"}
Rate each statement on the same scale.

Scale: Strongly disagree | Disagree | Neutral | Agree | Strongly agree

| qid | item |
|-----|------|
| prep | I came prepared for class. |
| engage | I stayed engaged throughout the lesson. |
| confidence | I feel confident using the new skill. |
```

## Basic prompt

```masteryls
{"id":"b1de730b-9331-4e2f-8c7b-b8ff66a51a04", "title":"Prompt", "type":"prompt" }
Ask the learner to craft a prompt.
```


## Surveys

```masteryls
{"id":"40824056-92f3-48e6-8f68-f0f63d67071f", "title":"Multiple select survey", "type":"survey",  "multipleSelect": "true" }
What would you have as a pet?

- [ ] 🐱 Cat
- [ ] 🐶 Dog
- [ ] 🐹 Hamster
- [ ] 🐠 Fish
- [ ] 🪨 Rock
- [ ] Other
```

```masteryls
{"id":"bd56d044-03ce-45f2-b004-462c911ce27d",   "title":"Multiple choice survey", "type":"survey" }
I found this instruction helpful?

- [ ] 🙂 Helpful
- [ ] 😐 **Somewhat** helpful
- [ ] 🙁 **Not** helpful
```

## Essay

```masteryls
{"id":"a29bf0da-4f3d-4219-9795-c6c1799c7dc6","title":"Essay","type":"essay"}
What is the **Fermi Paradox**?
```

## Submissions

```masteryls
{"id":"681edaf2-8c77-46cc-8014-f3ed1634b199", "title":"File submission", "type":"file-submission", "allowComment":true, "gradingCriteria":"it must have a cat" }
Provide a screen capture of your testing results.
```

```masteryls
{"id":"b4efafcb-d03f-40fc-bbda-87c19a48a6cc","title":"URL submission","type":"url-submission","allowComment":true, "gradingCriteria":"it must have a cat"}
Provide the URL of your production website.
```

## GitHub

Review the content found in a GitHub repository.

```masteryls
{"id":"6b1d1b1e-3d9a-4c2a-9d3e-2f2a7c9a1b44", "title":"GitHub submission", "type":"github-submission", "syncGrade":true, "autoGrade":false, "gradingCriteria":"- Find the section for HTML deliverable in README.md. This should contain a list of items. They all should be check and follow the pattern of the work item to do followed by what they did for the deliverable.\n- Examine the code and find where each of the deliverable items are located\n- Give feed back on the success/quality/effort of the work for each item"}

Push the HTML skeleton to your GitHub repository. Then provide URL for your repository.

_Example: https://github.com/webprogramming260/simon-html_
```

Ask questions about a GitHub code repository.

```masteryls
{"id":"5e2b9c41-7a3d-4f6e-9b18-c4d2e7a0f954", "title":"GitHub Questions - Code", "type":"github-questions", "questionCount":3, "maxAttempts":20, "syncGrade":false, "autoGrade":false, "gradingCriteria":"- Find the section for HTML deliverable in README.md. This should contain a list of items. These indicate the functionality the learner created in this codebase for this deliverable. All questions should only focus on the functionality referenced in these items.\n- Questions must only focus on evaluating their understand of HTML based upon the code they wrote.\n- Specifically look for questions that demonstrate important concepts for masterying HTML."}

Push the HTML skeleton to your GitHub repository. Then provide URL for your repository.

_Example: https://github.com/webprogramming260/simon-html_
```

Ask questions about a GitHub **Poetry** repository.

```masteryls
{"id":"7e08a271-8dde-451f-a148-83e2c9a916a1","title":"GitHub Questions - Poetry","type":"github-questions","questionCount":3,"maxAttempts":20,"syncGrade":false,"autoGrade":false,"gradingCriteria":"- Examine the repository files for poems. Ask questions about the poems. Focus on the meaning, types of poetry, and the validity of their interpretation if provided.\n- Specifically determine if the learner understands how poetry work mechanically and also if they are able to see their deeper meaning and value."}

Provide the URL for a repository of poetry.

_Example: https://github.com/leesjensen/random_
```


Ask questions about a GitHub **Legal** repository.

```masteryls
{"id":"1ec9ecf8-4688-4fa5-846a-f4de37715fe8","title":"GitHub Questions - Poetry","type":"github-questions","questionCount":3,"maxAttempts":20,"syncGrade":false,"autoGrade":false,"gradingCriteria":"- Examine the repository files for legal briefs. Ask questions about the briefs. Focus on the meaning, mechanics, and strength of position.\n- Specifically determine if the learner understands what a proper brief contains, if the arguments are valid, where the weaknesses are, and if the documents are structured correctly."}

Provide the URL for a repository of legal briefs.

_Example: https://github.com/leesjensen/random_
```



## Webpage

```masteryls
{"id":"b1de730b-9331-4e2f-8c7b-b8ff66a51a08", "title":"Web Page", "type":"web-page", "file":"instruction/topic1/starter-page.html", "height":"180px"}
<!DOCTYPE html><html lang="en">
<head><meta charset="UTF-8"><meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Welcome</title><style>
body { margin: 0; display: grid; place-items: center; min-height: 100vh; background: #232323; font-family: system-ui, -apple-system, sans-serif; color: #111; }
h1 { font-size: clamp(2rem, 8vw, 4.5rem); font-weight: 800; letter-spacing: -0.03em; text-align: center; background: linear-gradient(135deg, #6366f1 0%, #a855f7 50%, #ec4899 100%); -webkit-background-clip: text; -webkit-text-fill-color: transparent; animation: reveal 1.2s cubic-bezier(0.16, 1, 0.3, 1); }
@keyframes reveal { from { opacity: 0; transform: translateY(20px); filter: blur(10px); } to { opacity: 1; transform: translateY(0); filter: blur(0); } }
</style></head>
<body>
<h1>Welcome curious learner</h1>
</body></html>
```

## Webpage creation

```masteryls
{"id":"b1de730b-9331-4e2f-8c7b-b8ff66a51a05", "title":"AI Web Page", "type":"ai-web-page", "allowAiPrompt":true, "height":"150px"}
Revise the starter HTML manually, then submit.

~~~html
<h1>hello</h1>
~~~
```
