# Frontend Mentor - Recipe page solution

This is a solution to the [Recipe page challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/recipe-page-KiTsR8QQKm). Frontend Mentor challenges help you improve your coding skills by building realistic projects. 

## Table of contents

- [Overview](#overview)
  - [The challenge](#the-challenge)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [Continued development](#continued-development)
  - [Useful resources](#useful-resources)
- [Author](#author)
- [Acknowledgments](#acknowledgments)

## Overview

### Screenshot

![](./screenshot.png)

### Links

- Solution URL: [https://github.com/zenkarsha/recipe-page](https://github.com/zenkarsha/recipe-page)
- Live Site URL: [https://zenkarsha.github.io/recipe-page/](https://zenkarsha.github.io/recipe-page/)

## My process

### Built with

- Semantic HTML5 markup
- CSS custom properties
- Flexbox

### What I learned

First time to use native CSS nesting to structure the stylesheets.

For custom list marker color and position use `:before` to accomplish.
```css
li::before {
  content: "";
  position: absolute;
  left: 0;
  top: 50%;
  transform: translateY(-50%);
  width: 4px;
  height: 4px;
  background: black;
  border-radius: 50%;
}
```

### Continued development

Study how to use BEM naming rules.

### Useful resources

- [Google](https://www.google.com) - This helped me to finish this challenge more quickly.
- [The numeric list types don't apply the correct font-family](https://stackoverflow.com/questions/77945209/the-numeric-list-types-dont-apply-the-correct-font-family) - This help me to solve list font family issue.

## Author

- Website - [zenkarsha](https://zenkarsha.github.io/)
- Frontend Mentor - [@zenkarsha](https://www.frontendmentor.io/profile/zenkarsha)

## Acknowledgments
