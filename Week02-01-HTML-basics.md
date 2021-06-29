Objectives:
1. Introduction to HTML (markup language vs. markdown)
2. Activity: simple webpage with text, links, images
4. Semantic structure & accessibility
5. Activity: # (bypass block, permalink), alt-text
6. Discussion: decorative images


---
1. Introduction to HTML

HTML is, as you know, a hyper text markup language. What it means by markup in this context is close to a print-markup (=the process or result of correcting text in preparation for printing). You will make the text ready to publish internet by using special markups. As you can guess, the html was a dream of writers and publishers - to share the document through new media (= computer) between the readers and between the contents. It is adding additional information or quoting the contents - ultimately make the story richer with non-linear structure. Two stories you may want to check about the origin of hypertext - Ted Nelson's long project Xanadu, and CERN's development of WWW.

[The Curse of Xanadu - Ted Nelson's Xanadu project by Gary Wolf, Wired, 1995](https://www.wired.com/1995/06/xanadu/) or [printed text only version](TheCurseofXanadu_WIRED.pdf)

[Short History of HTML/HTTP/WWW by Berners-Lee](https://www.w3.org/People/Berners-Lee/ShortHistory.html)

The original html was, therefore, for the publication of the newspaper or a book online. Basically, you may want to make a title bigger than the other plain text. For example, the texts in the below look pretty similar as a text itself.

    Part I
    Some Non-human Robots
    I am not having the robot stories appears ini the order ini which they were written. Rather I am grouping them by the nature of the contents. In this first division, for instance, I deal with robots that have a non-human shape - a dog, an automobile, a box. Why not? The industrial robots that have come into existence in reality are non-human ini appearance. 


But, if you add markups like `<h1>, <h2>, or <p>: `
    
    <h1> Part I </h1>
    <h2> Some Non-human Robots <h2>
    <p> I am not having the robot stories appears ini the order ini which they were written. Rather I am grouping them by the nature of the contents. In this first division, for instance, I deal with robots that have a non-human shape - a dog, an automobile, a box. Why not? The industrial robots that have come into existence in reality are non-human ini appearance. <p>

The texts will look different:

  <h1> Part I </h1>
  <h2> Some Non-human Robots <h2>
  <p> I am not having the robot stories appears ini the order ini which they were written. Rather I am grouping them by the nature of the contents. In this first division, for instance, I deal with robots that have a non-human shape - a dog, an automobile, a box. Why not? The industrial robots that have come into existence in reality are non-human ini appearance. <p>

[This site](http://www.martinrinehart.com/frontend-engineering/engineers/html/html-tag-history.html) shows the list of the tags used from the original html (html1) and how they evolves to upper version of html (currently html5 is latest).

