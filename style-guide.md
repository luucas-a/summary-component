# Front-end Style Guide

## Layout

The designs were created to the following widths:

- Mobile: 375px
- Desktop: 1440px

> 💡 These are just the design sizes. Ensure content is responsive and meets WCAG requirements by testing the full range of screen sizes from 320px to large screens.

## Colors

### Primary

- Light red: hsl(0, 100%, 67%)
- Orangey yellow: hsl(39, 100%, 56%)
- Green teal: hsl(166, 100%, 37%)
- Cobalt blue: hsl(234, 85%, 45%)

## Gradients

- Light slate blue (background): hsl(252, 100%, 67%)
- Light royal blue (background): hsl(241, 81%, 54%)

- Violet blue (circle): hsla(256, 72%, 46%, 1)
- Persian blue (circle): hsla(241, 72%, 46%, 0)

### Neutral

- White: hsl(0, 0%, 100%)
- Pale blue: hsl(221, 100%, 96%)
- Light lavender: hsl(241, 100%, 89%)
- Dark gray blue: hsl(224, 30%, 27%)

### Notes

Use transparency to get the color variations necessary to match the design. Hint: look into using `hsla()`.

## Typography

### Body Copy

- Font size (paragraphs): 18px

### Font

- Family: [Hanken Grotesk](https://fonts.google.com/specimen/Hanken+Grotesk)
- Weights: 500, 700, 800

> 💎 [Upgrade to Pro](https://www.frontendmentor.io/pro?ref=style-guide) for design file access to see all design details and get hands-on experience using a professional workflow with tools like Figma.

:root {
/_ PRIMARY _/
--light-red: rgb(255, 85, 85);
--light-red-transparent: rgba(255, 85, 85, 0.1);
--orangey-yellow: rgb(255, 178, 30);
--orangey-yellow-transparent: rgb(255, 178, 30, 0.1);
--green-teal: rgb(0, 189, 145);
--green-teal-transparent: rgb(0, 189, 145, 0.1);
--cobalt-blue: rgb(46, 43, 233);
--cobalt-blue-transparent: rgb(46, 43, 233, 0.1);

/_ GRADIENTS _/
--light-slate-blue: rgb(117, 88, 255);
--light-royal-blue: rgb(79, 70, 229);

/_ CIRCLE COLORS _/
--violet-blue: rgba(43, 18, 216, 1);
--persian-blue: rgba(36, 33, 202, 0);

/_ NEUTRAL _/
--white: rgb(255, 255, 255);
--pale-blue: rgb(230, 242, 255);
--light-lavender: rgb(202, 198, 255);
--dark-gray-blue: rgb(48, 59, 90);
}
