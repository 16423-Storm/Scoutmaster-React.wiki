# Welcome to the contributing guide!

Scoutmaster is a project made for the community, and we want to thank you for taking time out of your day to make it a better tool for the community. Please read this full guide before you contribute. If you are contributing code, check the sidebar for the individual guides on each type (e.g. Backend, UI, Localization, etc...)

## Rules

To keep this project at its best quality and function, we need to set some ground rules:

- **ACT WITH GRACIOUS PROFESSIONALISM** - Be kind, and respectful to everyone here, we all humans, we all make mistakes, support those who make mistakes instead of ridiculing them

- **NO AI CONTENT** - All code and content made for this project must be 100% human made, this includes localization files too, they may not be translated by AI

- **NO SPAMMING** - If you have an issue/suggestion, search the [issues tab](https://github.com/16423-Storm/Scoutmaster-React/issues) _BEFORE_ you make a new one to see if it has already been made before by someone else

Now that the behaviour rules are set, there are some other rules related to code:

- **NO CLASSES** - Use functions instead

- **RELAVENT VARIABLE NAMES** - Don't name a boolean "pizza" if it has nothing to do with pizza

- **AVOID "ANY" TYPE** - Pretty much this entire codebase is written in typescript, and typescript forces types onto variables, do not try to get around this by using the any type, there is a reason it enforces types. This will be reviewed on a case by case basis, if you need to use any type, explain why in the pull request and/or issue.

- **FOLLOW CSS STRUCTURE** - This is if you write any css, there is a very specific class naming structure, it is: DEVICE-PAGE-SUBPAGE-COMPONENT, this means that a container that is for desktop, on the dashboard page, inside the prescout subpage would be DESKTOP-DASH-PRESCOUT-CONTAINER

- **WRITE JSDOCS** - It doesn't have to be fancy, but a simple, well-written jsdoc makes it very easy to know exactly what a function does, and makes it easier for coders in the future to understand your code

```typescript
/**
 * Clears localstorage
 */
export function clearLocalStorage() {
    localStorage.clear();
}
```

## Reporting Bugs

**SUPER IMPORTANT DISCLIAMER: IF YOU FIND A SECURITY RELATED BUG, DO NOT FOLLOW THE PROCESS BELOW, INSTEAD SEND AN EMAIL TO [sdhs_stormbot16423@outlook.com](sdhs_stormbot16423@outlook.com)**

To report a non-security bug, first, go to the [issues tab](https://github.com/16423-Storm/Scoutmaster-React/issues), and check if anyone else has already reported that bug, if they have, leave a comment that you also have the bug, if not, create a new issue. For your bug report to go smoother, it is a must that you answer these questions at the very top of your issue:

1. What device are you using? (You don't need to specify specific, but think, laptop, desktop, tablet, phone, etc)

2. What browser do you use?

3. What bug did you find?

4. What were you trying to do that the bug interfered with?

5. Is this a repeating issue or one time, if repeating, how often does it repeat?

6. (Optional, but helpful) Any screenshots?

Make sure to label this issue with the ```type: bug‼️``` label

## How to Make a Suggestion

To make a suggestion, simply go to the [issues tab](https://github.com/16423-Storm/Scoutmaster-React/issues) and check if anyone else has made the same suggestion, if so, leave a comment saying you also want this (it will make us put it higher on our priorities), otherwise, make a new issue, and explain what your suggestion is.

Make sure to label this issue with the suggestion label

## Code Review

Our process for reviewing the code you suggest is very simple, you make your pull request, and one of our coders will give you feedback, if it seems good and passes our testing, it will get put into the tool, otherwise, one of our coders will give you feedback on what may be wrong.

## Community

Consider joining [our discord](https://discord.gg/zbTEvwccV) to get update notifications and/or chat with other people that use and contribute to Scoutmaster!

# Thank You

Thank you for taking the time to read our guidelines, and an extra thank you if you do choose to contribute.
