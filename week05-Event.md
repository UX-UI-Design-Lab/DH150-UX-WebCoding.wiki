Objectives:
1. name, label
2. Activity: Screen reader
3. ARIA attributes
4. Accessibility functions: font-size + dark-mode
5. Assignment05 
6. Discussion: no aria is better than bad aria

---

As we add more interactive items, we have a more chance to have items that are not compliant to WCAG 2.1 success criteria. 

I will use ARC toolkit to inspect more of the code. It doesn't matter which tool you use and I want to introduce you some other tools -- this ARC extension feels more friendly (at least) for me to show the details of the code.

https://chrome.google.com/webstore/detail/arc-toolkit/chdkkkccnlfncngelccgbgfmjebmkmce?hl=en

Two main errors I want to resolve: 1) the input form doesn't have a label (=so there is no accessible name for it, which means screen-readers or assistive technology cannot get what that text-alternative is about). 2) the icon buttons for the social media may look nice but not so kind to screen-reader, because they don't have a label (again). 

>> Controls, Input: If non-text content is a control or accepts user input, then it has a name that describes its purpose. - https://www.w3.org/TR/WCAG21/#non-text-content

>> name: text by which software can identify a component within Web content to the user. The name may be hidden and only exposed by assistive technology, whereas a label is presented to all users. In many (but not all) cases, the label and the name are the same. - https://www.w3.org/TR/WCAG21/#dfn-name

The `<label>` seems to be the one we need to add.  

-----

To experience what matters for screen reader -- Let's check how the screen-reader understands the website. 

I will use screen-reader in Chrome extension:
- https://chrome.google.com/webstore/detail/screen-reader/kgejglhpjiefppelpmljglcjbhoiplfn?hl=en

or, you can use your OS system's accessibility features.

- For MacOX: 
https://support.apple.com/guide/mac-help/use-accessibility-features-mh35884/mac

- For Windows:
https://support.microsoft.com/en-us/topic/set-up-your-device-to-work-with-accessibility-in-office-365-a0ca81c1-fa3e-417e-9d3b-78b8816fce58?ui=en-us&rs=en-us&ad=us

- For Windows only (NVDA) https://www.nvaccess.org/

You may want to experience the website by only listening - try it without watching the screen (or make the screen really dark).  Can you find what is the problem with the labels (and links)? 

----