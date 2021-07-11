Objectives:
1. Review a:focus and :hover
2. CSS border, filters, cursors, visibility
3. Activity: buttons
4. Basics of input forms
5. Assignment04: tab-index

---

To start with, I would like to check your experience of interface design in color variation. (and other fun ideas that might come to you to apply some "styles" including animation.) What was the feeling like to have a power to control the visual outcomes? (was it exciting, satisfying, and/or scary, intimidating...?)

---

About color contrast, what was your tactic to choose the color-pairs (background vs. foreground) by considering web-accessibility? What did you learn about the contrast-ratio 4.5:1, was it easy to satisfy the ratio? (or not?) Which tool(s) did you used? Any review on the tools?

---

### focus color

Let's start with the color. We have two main colors in use (background and text-foreground). But you may have felt, you need to use another color for interactive contents, such as hyperlinks and buttons. These are often called "focus" color that draw main attention of the users for a "call for action". This focus color really needs to distinguished but not too disturbing way - also harmonious with the background and text-color, and the necessary visual elements (like brand-logo color scheme). I will ask you to include the core visual (the brand-logo) for reference. (and you may need to adjust your color scheme, if you haven't refer to the logo colors). Let's review your design and see what would be a good candidates for the focus color. 

The useful tool to abstract the colors is https://color.adobe.com/create/image

You can upload the logo image and analyze which colors are used (and get the color codes). I strongly recommend you to use this type of the color analysis tool (or similar), not depending on your own eyes. Because the perception of the colors are very sensitive to the context, so what you think as the color (ex. red) may not be the red precisely. Also, you may keep in mind that the color in use (code) can be the mixture of several layers (by opacity or alpha). 

If you pick the focus color, you need to check the color contrast to the background. And if the focus color is used for buttons (=background), you need to check the button-label text color too.

---

Suppose that we have decided a focus color. Then, let's make a simple button.

I will test with the "skip to content" hyperlink. 

I reviewed the getty front page (https://getty.edu/) - the logo is luckily black and white. And it seems that they used blue as the focus color (or hyperlinks) mainly. When you inspect the element, you can find the relevant css code when you open the styles tab (usually there are several windows below the html code - see the screenshot below).

![how to check elements > styles](#)

It is interesting to see that how many blues they used!

(if you are curious about `--*`, it is a variable definition - you can define variable in css and use the value whenever it is needed. Read more here: https://developer.mozilla.org/en-US/docs/Web/CSS/Using_CSS_custom_properties)

Let's use that blue #1a47b8; as button background. And if I use white - the contrast ratio seems very good, over 7:1 (WCAG2.1 AAA level) https://contrast-ratio.com/#white-on-%231a47b8 

     a {
          color: #1a47b8;
     }

     a:hover {
          background-color: #1a47b8;
          color: white;
     }

and also, when it is focused          

     a:hover, a:focus {
          background-color: #1a47b8;
          color: white;
     }

We will explore some CSS properties to decorate the style of hyperlink that looks more "clickable".

### CSS border, filters, cursors, visibility

Since I would like to develop my own style about button, I think it is good to make a class (so I can apply that style to the multiple items). Let's call it myButton. I can rewrite all again with `.myButton'

     .myButton {
          color: #1a47b8;
     }

     .myButton:hover {
          background-color: #1a47b8;
          color: white;
     }

     .myButton:focus {
          background-color: #1a47b8;
          color: white;
     }

Then, in `<html> ... <a ...` I will add the class information to "skip to content" and "back to top".

    <a class="myButton" href="#main"> skip to content </a>
       ...
    <a class="myButton" href="#main"> back to top </a>

Test the preview, hover the mouse over those hyperlinks. 

---
#### round shape (by border-radius)

Let's make the area visually polished (this means, it won't affect the accessibility but only increase (maybe) perceived friendliness. 

First, you can make the rectangle (in focus color) rounder by using CSS property `border-radius`. By default the radius (at the corner of the rectangle) is set as 0, so the corner is in a sharp 90deg or right angle. If you increase the number, the corners will turn rounder. 

     .myButton {
          border-radius: 10px;
          color: #1a47b8;
     }

You can put the absolute value (in pixels or em). Or, if you put %, it will calculate the ratio of the length (width of the rectangle vs. height). 50% is make the corder like circle (or ellipse, depending on the ratio of the rectangle or box).

     .myButton {
          border-radius: 50%;
          color: #1a47b8;
     }

for the basics of border-radius -- https://developer.mozilla.org/en-US/docs/Web/CSS/border-radius

The value 50% is actually short-hand of the ratio `50% / 50%`, the first 50% is from horizontal and the second 50% is for the vertical. 

     .myButton {
          border-radius: 50% / 50%;
          color: #1a47b8;
     }

If you want to change the ratio, you can use `/` to define the ratio. For example, if I want to have 20% from the horizontal and 50% of the vertical (the height of the box), `20% / 50%'. CSS will calculate the number and set as the radius of the border. 

---

If you want to have circular ends, the easiest way is to set the border-radius by the half of the height of the box (or the smaller length either width or height). I set the line-height as 2.5em and set the padding 1em, so the height would be 4.5em = 2.5em (content height) + 2em (top + bottom padding). The half would be 2.25em. (or more, it won't change the rounding more rounder visually, if you put the greater number in this case).

     .myButton {
            padding: 1em;
            line-height: 2.5em;

            color: #1a47b8;
            border-radius: 2.25em;
     } 


---

If you put only one number, the all four corners will have the same radius. But you can separately apply the different values for each corner. 

         border-radius: 50%;

is actually for the four corners, from the top-left clockwise : top-left, top-right, bottom-right, bottom-left corners. (be cautious, NO comma but Space)

         border-radius: 50% 50% 50% 50%;

or separated by each of the four corner.

         border-top-left-radius:     50%;
         border-top-right-radius:    50%;
         border-bottom-right-radius: 50%;
         border-bottom-left-radius:  50%;

So, if you want to make the shape of rectangle looking like a leafy rounded only diagonally, such as top-right and bottom-left, you can try:

         border-radius: 0% 50% 0% 50%;

or separated by each of the four corner.

         border-top-left-radius:     0%;
         border-top-right-radius:    50%;
         border-bottom-right-radius: 0%;
         border-bottom-left-radius:  50%;

and again, for this diagonal situation another shorthand would be:

         border-radius: 0% 50%;

For the advanced code for border-radius, please check the reference (CSS Secret ch.9 Flexible Ellipses)  

---

#### border

Beyond this `-radius`, you can do more with border. On the very top view, `border` is a css property to set the outline. The basic values you can start to setup the border are border-width (ex. 1px), border-style (ex. solid, default none), and border-color (ex. black). 

      border: 1px solid hsla(223, 50%, 50%, 0.5);

https://developer.mozilla.org/en-US/docs/Web/CSS/border

---

### activity: create your own button style(s)

by making `<a>` hyperlink look more clickable 
by using `<button>`
by making button by using `<input type="button">`

https://stackoverflow.com/questions/2906582/how-to-create-an-html-button-that-acts-like-a-link

### More input forms




### tab-index

The goal of this week is to polish the interface, especially key navigations with tab-index (and focus). 
