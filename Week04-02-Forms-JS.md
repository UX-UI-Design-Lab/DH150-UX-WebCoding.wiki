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

`<input>` can cover almost everthing listed above by its attribute type. 

https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input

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

It has the brand title, and input box, and a button! But let's make it look better (some css style - will mimic the google site). I will wrap `h1`, `input`, and `button` with `div` so that they can move them as one box. Then, pull that box down located in the center of the screen. This is a useful css code when you want to place the item centered (horizontal + vertical). 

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

---

Just for fun, maybe we can add search icon and change the button as "search" 

- go to https://fonts.google.com/icons
- find "search" icon, https://fonts.google.com/icons?icon.query=search
- click the icon you want to use in order to open the right panel with instruction
- copy the icon font code (html) `<span class="material-icons-outlined"> search </span>`
- paste the code inside `<button>` in your html
- click "instruction" of the right panel, click the second tab "Guides" and click the matieral icon guide or visit: https://developers.google.com/fonts/docs/material_icons#setup_method_1_using_via_google_fonts
- copy the link code `<link href="https://fonts.googleapis.com/icon?family=Material+Icons"
      rel="stylesheet">` and paste in your `<head>`

     <html>
     <head> 
       <link href="https://fonts.googleapis.com/icon?family=Material+Icons" rel="stylesheet">
     </head>
     <style>
     ...
     </style>


---

### Javascript, basics

#### `<script>` location

#### basic syntax

#### setting up 

#### html DOM

---

#### activity: JS DOM manipulation

---


