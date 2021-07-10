Objectives:
1. basics of input forms
2. CSS border, filters, cursors, visibility
3. activity: buttons
4. javascript and HTML DOM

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

### basics of input forms

The goal of this week is to polish the interface, especially key navigations with tab-index (and focus). 

Suppose that we have decided a focus color. Then, let's make a simple button.

I will test with the "skip to content" hyperlink. 

I reviewed the getty front page (https://getty.edu/) - the logo is luckily black and white. And it seems that they used blue as the focus color (or hyperlinks) mainly. When you inspect the element, you can find the relevant css code when you open the styles tab (usually there are several windows below the html code - see the screenshot below).

![how to check elements > styles](#)

It is interesting to see that how many blues thy used!

(if you are curious about --* in css properties, actually it is a variable definition - you can define variable in css and use the value whenever it is needed. Read more here: https://developer.mozilla.org/en-US/docs/Web/CSS/Using_CSS_custom_properties)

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

This is the starting point how much we want to decorate the style of hyperlink that looks more "clickable".

---



### CSS border, filters, cursors, visibility



### activity: buttons

https://stackoverflow.com/questions/2906582/how-to-create-an-html-button-that-acts-like-a-link

### javascript and HTML DOM
