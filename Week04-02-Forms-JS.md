Agenda:
1. Review/ Discussion: Lighthouse accessibility score
2. (Input) forms
3. Javascript html DOM manipulation 

---

### Accessibility score

We will start with the Chrome lighthouse accessibility scoring - if we understand how they calculate, it is helpful for us to code properly.

https://web.dev/accessibility-scoring/

Is there anything you found it interesting? solve your curiosity why in certain context your score gets down? Discuss and share your thoughts.

---

Let's see what kind of audit items are related to buttons, (hyper-)links or interactive elements. 

* buttons do not have an accessible name
* links doesn't have discernible name

What do you think about these? Why do you think it matters how to name/label the buttons or links? Any specific example in experience? There are more audit items relevant in the below:

* form fields have multiple labels.
* frame or iframe elements do not have a title
* image elements do not have [alt] attribute
* input type="image" elements do not have [alt] text
* form elements do not have associated labels
* object elements do not have [alt] text

---

### Form

`<form>` is html element that sets up to process the user's inputs. `<form>` in itself doesn't work or show anything but it serves to deliver the information collected by its children (or the user input elements it contains) to back-end servers. therefore, in `<form>`, we expect to have "submit", either as a button, to activate the delivery action between front-end (the webpage) to the back-end (network, or more specifically HTTP protocol). 

https://developer.mozilla.org/en-US/docs/Web/HTML/Element/form

The elements you can include in `<form>` box are: `<button>`, `<fieldset>`, `<input>`, `<object>`, `<output>`, `<select>`, `<textarea>`. We will focus on `<input>` and `<button>` in this demo.

https://developer.mozilla.org/en-US/docs/Web/API/HTMLFormElement/elements

`<input>` can cover almost everthing listed above by its attribute type. You can particularly indicate what kind of input you are expecting. 

https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input

https://developer.mozilla.org/en-US/docs/Learn/Forms/HTML5_input_types

---

Let's try one! The most frequently used case would be search. Maybe we can have fun to make a google like search site (of course it is fake, for markup only). So, I will put the basic layout of the information. 

     <html>
     <head> </head>
     <style> </style>
       <body>

         <h1> Goooogle </h1>
         <input> search anything </input>
         <button> submit </button>

       <script> </script>
       </body>
     <html>


You can also use `<input type="button" ...>` instead of `<button>`. They are pretty similar but `<button>` can be easier to change styles. 

https://developer.mozilla.org/en-US/docs/Web/HTML/Element/button

---

Now It has the brand title Gooooogle, and input box, and a button! But let's make it look better (some css style - will mimic the google site). I will wrap `h1`, `input`, and `button` with `div` so that they can move them as one box. Then, pull that box down located in the center of the screen. This is a useful css code when you want to place the item centered (horizontal + vertical). 

     #searchBox {
       position: absolute;
       top: 50%;
       left: 50%;
       transform: translate(-50%, -50%);
     }

make all center-aligned.

     #searchBox {
       ...
       text-align: center;
     }

Make the logo bigger (and responsive by using viewport unit vw) in a different color. First name it with id:

      <h1 id="logo"> Goooogle </h1>

Then add css codes in style:

     #logo {
       font-size: 10vw;
       color: hsla(220, 50%, 50%, 0.9);
     }

(if you want to make the colorful rainbow logo, try <span> to change each letter's color)

     <h1 id="logo"> <span id="redG">G</span>oooogle </h1>

and style,

     #redG {
       color: red;
     }

---

Let's work on the input box. First, I will put the "search anything" as a default input of the box (= placeholder) which will be removed when a user starts typing in the input box.

     <input type="search" id="searchInput" placeholder="search anything">  </input>
      
And setup this for the any text input (by type = "text" or "search", they are pretty same). then, make the input box size properly - by font-size (to make the font responsive, I used vw and em together). 

     #searchInput {
       width: 100%;
       font-size: calc(0.5vw + 1em);
       padding-top: 0.5em;
       padding-bottom: 0.5em;
       padding-left: 1em;
       padding-right: 2.5em;
       border-radius: 1.25em;

       border: 1px solid hsla(0, 0%, 70%, 0.5);
     }

And setup the button style (I will share the font-size and padding) and use the logo color as a focus color. 

       #searchBTN {
         font-size: calc(0.5vw + 1em);
         padding: 0.5em 1em;
         border-radius: 1.25em;
         margin: 0.5em;
         background-color: hsla(220, 50%, 50%, 0.9);
         color: white;
         border: 1px solid hsla(220, 0%, 70%, 0.5);
       }

Maybe good to add hover effect with a shadow:

     #searchInput:hover {
       filter: drop-shadow(1px 1px 5px hsla(220, 0%, 70%, 0.7))
     }

In addition, for the button, I will add css code to change the cursor to make the cursor shape as pointer:

     #searchBTN:hover {
       filter: drop-shadow(1px 1px 5px hsla(220, 0%, 70%, 0.7));
       cursor: pointer;
     }

Maybe better to have stronger visual focus, since the blue over blue button may not be easy to spot. You can add multiple borders, especially using box-shadow. You can see at least three ways you can add the border lines.

     #searchBTN:focus {
       filter: drop-shadow(1px 1px 5px hsla(220, 0%, 70%, 0.7));
       border: 3px solid hsla(220, 50%, 70%, 0.5);
       box-shadow: 0px 0px 0px 6px hsla(320, 50%, 50%, 0.5);
       outline: 5px solid hsla(320, 50%, 50%, 1);
     }

     #searchInput:focus {
       filter: drop-shadow(1px 1px 5px hsla(220, 0%, 70%, 0.7));
       border: 1px solid hsla(220, 50%, 70%, 0.5);
       box-shadow: 0px 0px 0px px hsla(320, 50%, 50%, 0.5);
       outline: 5px solid hsla(320, 50%, 50%, 1);
     }


It is enough review for styling - so let's make this work. I will set name attribute of input so I can use the entered input value (typing) later. Then, I will wrap the user-input part with `<form>`

     <div id="searchBOX">
       <h1 id="logo"> Goooogle </h1>
       <form>
         <input type="search" id="searchInput" name="searchQuary" placeholder="search anything">  </input>
         <button id="searchBTN">
           search
         </button>
       </form>
     </div>


---

What I plan to do is to use the user's input (a word) and replace the Goooogle logo with that word. It is the ultimate goal the activity. But first, we need to understand how javascript works (over html).

---

### Javascript, basics

Javascript is (metaphorically) the group of servants - if you remember Downton Abbey, they are hidden and work silently and follow the directions. But each of them are very much isolated and can see only what they are supposed to know (or be allow to know). Therefore the direction (script) should be written based on their ability. 

To start, you can check if you can communicate via javascript. In `<script>`, try:

- `alert("hi!");`
- `console.log("hey~");`

Alert message box will be shown with the text "hi!". If you open inspect > console (and check the log), you can see "hey~" there. I prefer using the silent hidden way by console.log - alert is sometimes too bothering and hard to turn off. 

These are often used to check what javascript understand by that line of the code. If the message shows something different from what you expect, you need to check the logic or pre-condition you assumed what javascript would know, but actually not.

#### html DOM

The cool thing javascript can do is to access the every corder of html and do what you commend to do. But, to make it possible, javascript first need to know the structure of the house (html), for example where is the main room, where is master's bed room, where is kitchen, where is library. The structure of html (house) that javascript understand is called "Document-Object-Model" or DOM.

https://developer.mozilla.org/en-US/docs/Web/API/Document_Object_Model/Introduction 

In javascript, the content and structure of `<html>` that javascript belongs to is "document". The document has tree structure (but not the tree in the nature but tree in data structure). Each tag (html element) is a node of the tree.

![html DOM](https://www.w3schools.com/whatis/img_htmltree.gif)

from https://www.w3schools.com/whatis/whatis_htmldom.asp

---

https://developer.mozilla.org/en-US/docs/Web/API/Document_object_model/Locating_DOM_elements_using_selectors



#### basic syntax

#### setting up // location of script


---

#### activity: JS DOM manipulation

---


