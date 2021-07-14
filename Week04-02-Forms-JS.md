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

But, I feel it looks heavy - so I will pull the searchBox up. and make all center-aligned.

     #searchBox {
       position: absolute;
       top: 50%;
       left: 50%;
       transform: translate(-50%, -100%);

       text-align: center;
     }

Make the logo bigger (and responsive by using viewport unit vw) in a different color. First name it with id:

      <h1 id="logo"> Goooogle </h1>

Then add css codes in style:

     #logo {
       font-size: 10vw;
       color: hsla(220, 50%, 50%, 0.9);
     }



---

### Javascript, basics

#### `<script>` location

#### basic syntax

#### setting up 

#### html DOM

---

#### activity: JS DOM manipulation

---


