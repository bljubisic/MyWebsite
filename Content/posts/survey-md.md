---
date: 2024-06-27 19:34
description: survey-md or How to Make a Survey Out of Markdown
tags: Svelte, Markdown, Survey, Typescript, Javascript
---

#  survey-md or How to Make a Survey Out of Markdown

When challange appeared to either use survey framework or to build our own for a project that we were assign to, for me, it was a perfect opprtunity to try and create a survey tool that would use markdown as a underlying format. I quickly tried to find if there was anything on the market that was using the same principle and could only find this, [surv.app](https://github.com/Fedia/survapp). This was the only thing that resembled what I wanted to have in our survey tool. It had simple Markdown extension that allowed easy way of formulating questions and also, it also included few simple question types, like single choice, multiple choice, open ended and number questions. But it had one big disadvantage, it was a node.js app, so server side, and I wanted a framework that we could add to our already existing app. Ok, so I had a task in my hands, to rewrite server side app to a client based framework. 


## Structure of the framework

I used svelte for this as the oringinal app was built on svelte so I could re use most of the parts. The main part is of course md.js which I took with minimal changes and also SurveyNode.svelte, SurveyPrint.svelte and SurveyQuestion.svelte. I made small changes to the original files, just to make them suitable for framework usage. Also, I have added new question type, as that was needed for our project, matrix question. Let me walk you through the structure of the project.

Main action is done in md.js file, which is responsible for parsing the markdown strings and recognizing where the questions are. 
In addition to general parser, there are three svelte components that are responsible for markdown rendering on the screen. First two are pretty obvious ones, ```SurveyNode.svelte``` and ```SurveyPrint.svelte``` responsible for rendering the pure markdown, like paragraph or regular text with markdown syntax. The third one is the one responsible for rendering the question, ```SurveyQuestion.svelte```. This is where all the question types resides. Just recently I have added matrix type of the question, which distributes the answers in a matrix type. This was done by introducing new param called matrix with format: 

```markdown
?question_name matrix='strongly disagree, disagree, agree, strongly agree'
``` 

after which normal options follows. 

Each question response is stored in context which is essential when setting up the question within your app. When ever you call 
```typescript
<SurveyNode>
``` 
you need to add parameters to it:
```typescript
<SurveyNode {node} bind:context {next}>
```
Node here is an actuall parsed markdown string, context is js object which at the initialization has an id and started_at properties, and will contain all of the answers in an object ```{[question_name]: value}```. Next is an function which will be called when survey needs to move forward with the questions. It is completely empty at the start, and you need to supply the code for it.

### Question Ruleset

As said earlier, questions are marked with markdown extension:

```
?question_name options params=value
```

This question mark ```?``` should always be at the begining of the line imidietely followed by question name. This question name is important later. Right after this definition of question there are two options to continue. In first, when you just enter a line of text like: ```This is a placeholder```, that would mean that you have created an open ended question which will result in rendered text input with 'This is a placeholder' as placeholder text. In second, if you enter something like this:
```markdown
- Option 1
- Option 2
- Option 3
```
will result in single or multiple choice question and would be rendered either as radio buttons or checkboxes. Matrix questions I have already explained, so we only have left open ended questions which are the simplest one:
```
?question_name
placeholder text
```

### How to use it in code

Once you have your markdown ready, you need to structure your code to accomodate it. With what I already showed you, it is pretty easy to do. First of all, you need to set up your context which should look like this on initialization:

```javascript
  let context = {
      uid: uid(),
      started_at: new Date().toISOString().substring(0, 19).replace('T', ' ')
    };
```

All of your question responses would reside in Typescript object in format 

```javascript
context['question_name'] = response
```

Also, you need to provide next fuction which will provide logic for progressing to new page (new question). Prev function can also be provided. In addition to this, within your questions you can have branching options, conditional skipping questions or progressing to the certain question. You don't need to do any of that with the code, all of that is done within markdown scripts.
All condition statements begins with the character @ as the first character of the line, followed by javascript expression. If you want to include previous questions, you can do that by writing sometjing like this:

```markdown
@ context['question_name'] === response
```

The question, or page will be rendered only if the condition is met. If not, it will be skipped. On one page you can have multiple questions.

After this you need to add your page, as string, and parse it using md.js. The result of that parsing is fed to the SurveyNode in code that looks something like this:

```javascript
<div class="viewport typo">
{#each data.post.content as page, i}
  {#if i === pageIndex}
    <div
      class="view">
      <div class="view-body">
        {#each page.children as node}
          <SurveyNode {node} bind:context {next} />
        {/each}
      </div>
    </div>
  {/if}
{/each}
</div>
```

As you can see, each question is viewed as a node and will be separately parsed and rendered on the screen. SurveyNode is responsible for this. You may ask, but where is SurveyQuestion now? Well, SurveyQuestion is called by SurveyNode any time that question is recognized within the markdown string. Same parameters will be passed to it, context and next function.

### Future of the project
So far, I see this project as a open sorced project that shall remain so. In future I could see adding React or Angular support to it, but most interesting for me is moving this kind of rendering of questions to iOS and implementing all of this in Swift. Stay tuned...


