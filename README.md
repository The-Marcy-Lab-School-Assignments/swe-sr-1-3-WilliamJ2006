# swe-sr-1-3

## Setup

For guidance on setting up and submitting this assignment, refer to the Marcy lab School Docs How-To guide for [Working with Short Response and Coding Assignments](https://marcylabschool.gitbook.io/marcy-lab-school-docs/how-tos/working-with-assignments#how-to-work-on-assignments).

Here are some useful commands to remember.

```sh
npm i                   # install dependencies
git checkout -b draft   # switch to the draft branch before starting

git add -A              # add a changed file to the staging area
git commit -m 'message' # create a commit with the changes
git push                # push the new commit to the remote repo
```
## Question 1

Read the documentation for `findIndex` and `indexOf` on MDN:
- [findIndex](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/findIndex)
- [indexOf](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/indexOf). 

Explain the difference between the methods and explain when you would choose one over the other. Provide examples to enhance your response.

### Response

Add your response here...

The difference between `findIndex` and `indexOf` is `findIndex` is uses a **callback** function and uses a conditional to return the first index with an element that fufills that condition. `indexOf` on the other hand returns the index with an element that matches what you pass into it.

I would choose `findIndex` when I don't know the specific element in the array but rather one that fits a condition like being greater than a number or less than a number, or being a string thats a certain length. I would use `indexOf` when I need the index of an element that I know is already in the array.

```js
const arrOfNames = [`Mark`, `Usher`, `Chris`, `Majeed`, `William`];

// Uses a callback function and conditional, will return 2 because the string that fits the condition is index 2.
arrOfNames.findIndex(string => string[0] === `C`)

// Doesn't use callback function and will return 3 because thats where the element `Majeed` is in the array.
// indexOf also doesn't work if you're using an array of objects and are trying to find the index of when a property is a specific value.
arrOfNames.indexOf(`Majeed`)
```