# Welcome to the contributing guide!

Scoutmaster is a project made for the community, and we want to thank you for taking time out of your day to make it a better tool for the community.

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

