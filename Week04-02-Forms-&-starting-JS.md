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


---

### Javascript, basics

#### `<script>` location

#### basic syntax

#### setting up 

#### html DOM

---

#### activity: JS DOM manipulation

---


