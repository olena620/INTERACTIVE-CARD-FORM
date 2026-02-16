# Frontend Mentor - Interactive card details form solution

This is a solution to the [Interactive card details form challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/interactive-card-details-form-XpS8cKZDWw). Frontend Mentor challenges help you improve your coding skills by building realistic projects. 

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

### The challenge

Users should be able to:

- Fill in the form and see the card details update in real-time
- View the optimal layout depending on their device's screen size Receive error messages when the form is submitted if:
- See hover, active, and focus states for interactive elements on the page

### Screenshot

![](./screenshot.jpg)

Add a screenshot of your solution. The easiest way to do this is to use Firefox to view your project, right-click the page and select "Take a Screenshot". You can choose either a full-height screenshot or a cropped one based on how long the page is. If it's very long, it might be best to crop it.

Alternatively, you can use a tool like [FireShot](https://getfireshot.com/) to take the screenshot. FireShot has a free option, so you don't need to purchase it. 

Then crop/optimize/edit your image however you like, add it to your project, and update the file path in the image above.

**Note: Delete this note and the paragraphs above when you add your screenshot. If you prefer not to add a screenshot, feel free to remove this entire section.**

### Links

- Solution URL: [Add solution URL here](https://your-solution-url.com)
- Live Site URL: [Add live site URL here](https://your-live-site-url.com)

## My process

### Built with

- Semantic HTML5 markup
- CSS custom properties
- Flexbox

**Note: These are just examples. Delete this note and replace the list above with your own choices**

### What I learned

In this section I would like to recap some of my major learnings while working through this project. To create this project I used flexbox laying elements in row and column, in various passagges I used the technique of elements positioning on the page, and one of my major learnings was to build forms for the credit card details and to choose the corrrect property and value to style text and number inputs in normal as well as in focus states. In order to set limits for the data input I used some js strings.  

To see how you can add code snippets, see below:

```html
  <h1>Some HTML code I'm proud of</h1>

<div class="number-section flx">
          <div class="expiry-date flx-column">
            <label for="month">Exp. Date (MM/YY)</label>
            <div class=" calendar flx">
              <input class="space-grotesk" type="text" name="month" id="month" placeholder="MM" pattern="[0-9]{2}" inputmode="numeric"
                oninput="this.value = this.value.replace(/\D/g, '').slice(0, 2)">
              <input class="space-grotesk" type="text" name="year" id="year" placeholder="YY" pattern="[0-9]{2}" inputmode="numeric"
                oninput="this.value = this.value.replace(/\D/g, '').slice(0, 2)">
            </div>
          </div>
          <div class="validation-code flx-column">
            <label for="number-cvc">CVC</label>
            <input class="space-grotesk" type="number" id="number-cvc" placeholder="e.g. 123" pattern="[0-9]{3}" inputmode="numeric"
              oninput="this.value = this.value.replace(/\D/g, '').slice(0, 3)">
          </div>
```css
input[type="number"]:focus {
            outline: none;
            border: 1px solid transparent;
            background-origin: border-box;
            background-clip: padding-box, border-box;
            background-image: linear-gradient(white, white),
                linear-gradient(to bottom, hsl(249, 99%, 64%), hsl(278, 94%, 30%));

        }
```
```js
<input class="space-grotesk" type="number" id="number-cvc" placeholder="e.g. 123" pattern="[0-9]{3}" inputmode="numeric"
              oninput="this.value = this.value.replace(/\D/g, '').slice(0, 3)">


### Continued development

Being a beginner I need to hone my skills a lot. In the future I will continue focusing on building forms, refining my skills in elements positioning on the page.

### Useful resources

- [Example resource 1](https://www.example.com) - This helped me for XYZ reason. I really liked this pattern and will use it going forward.
- [Example resource 2](https://www.example.com) - This is an amazing article which helped me finally understand XYZ. I'd recommend it to anyone still learning this concept.


- Website - [Add your name here](https://www.your-site.com)
- Frontend Mentor - [@yourusername](https://www.frontendmentor.io/profile/yourusername)
- Twitter - [@yourusername](https://www.twitter.com/yourusername)
