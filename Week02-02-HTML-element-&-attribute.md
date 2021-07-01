Objectives:
1. understand html elements and attribute
2. activity: accessibility audit (automated testing, screen-reader, manual testing)
3. ARIA attribute
4. (advanced: concepts of xml, json, schema.org)

---

### html elements and their attribute

Now we get a bit familiar to html tags, let's try more. I will start with the semantic structure from the top and briefly cover the elements that are used in that context. It is useful to know what kind of html structure behind what you see on the website. For example, this getty research site has, nav, header (logo), side-menu(left), main contents, side-menu(right), and footer. 

<table>
<tr> 
<td> <img src="https://UX-UI-Design-Lab.github.io/DH150-UX-WebCoding/Getty-research-top.png" width="300px"></td> 
<td> <img src="https://UX-UI-Design-Lab.github.io/DH150-UX-WebCoding/Getty-research-bottom.png" width="300px"> </td> 
</tr>
</table>

#### list for `<nav>`

If you use inspect > Elements, you can see the black menu bar (Exhibitions & Events, Special Collections, ...) has id="smoothmenu1" (and class ="ddsmoothmenu", we will learn about class next week). Inside of that `<div id="smoothmenu1" ...>`, you can see `<ul>` and many `<li>` and `</li>`. This structure is a list - and you can use it for bulleted list (= ul means [unordered list](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/ul)). Many recent menus that may have submenu with drop-down list have this tags. 

You can use ordered list `<ol>` for numbered list. Definition list `<dl>` is the specific cases when you want to provide a term `<dt>` with a description `<dd>` 

https://accessibility.oregonstate.edu/lists

https://www.w3.org/TR/WCAG20-TECHS/H40.html

https://www.w3.org/WAI/tutorials/page-structure/content/

#### table, figure

The table allows you to organize the information by 2-dimensional space. It is very visually oriented metaphor, because for the web-accessibility, or if you want to understand the information by listening (ex. Alexa, read the table ini the document), the information needs to be spread out into linear form (either following row - horizontal or column - vertical). Calendar is also the form of table, which we need to improve in terms of accessibility. so, keep in mind that weakness of tabulated data. I used a table to show the image in two columns above.

     <table>
          <tr> 
               <td> <img src="https://UX-UI-Design-Lab.github.io/DH150-UX-WebCoding/Getty-research-top.png" width="300px"></td> 
               <td> <img src="https://UX-UI-Design-Lab.github.io/DH150-UX-WebCoding/Getty-research-bottom.png" width="300px"> </td> 
          </tr>
     </table>

Another useful element to group the supplementary information together is `<figure>`. For example, the image can be presented with the captions, and figure can include the `<figcaption>` for the caption and the main image.

     <figure  >
         <figcaption>G3: SpaceBear sales volume</figcaption>
         <img src="…" alt="SpaceBear sales diagram, showing the huge success in Q4" longdesc="…">
         <a href="…">Long Description</a>
     </figure>

#### item* attribute (schema.org)

#### `<div>` and `<span>` and `<p>`

move forward to css(styling).

---

### accessibility audit (automated testing, screen-reader, manual testing)

Guest Lecturer: Grace Zhu

---

activity: tab-index + screen-reader toward manual testing

---

### ARIA attribute

We will preview a bit of ARIA, mostly concepts to understand the magic behind the scene (of screen reader). But the details with learn-by-doing will come later when we cover javascript.

---

### (advanced: concepts of xml, json)

What is then, xml or json? When do we need them, for what? I hope some of you can help me to show the example you worked with, if you are familiar with them. 
