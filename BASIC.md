---

[![](https://img.shields.io/badge/_⚠_WARNING_!!_-orange.svg)]()

<b>THIS REPOSITORY WILL BE UPDATED TO VERSION 2.8.X IN  DAYS... PLEASE LEAVE THE MAXIMUM CONTENT POSSIBLE ON YOUR SITES AND DO NOT USE CDNs.
THANK YOU </b>

[![](https://img.shields.io/badge/_⚠_IMPORTANT!!_-gray.svg)]()

Kimera CSS is approaching its peak. Over the next 4 months we will build the last parts and prepare the work for major changes and new projects combined. These steps towards the future will necessarily involve: change of name, development agency, and obsolescence of all the static urls currently in use. It will be a profound transformation.

We invite everyone to download and update the packs used to avoid finding themselves with no references on their sites and apps. In summary "**don't rely on cdn! They will probably be lost**"

thank you all.

---

If you like this project, you would like to click on the ★ above the [github page](https://github.com/ShapeGroup/kimera-frontend-framework) and follow us on the official fanpage: [kimera framework](https://www.facebook.com/KimeraFramework)

---

&nbsp;

![](https://raw.githubusercontent.com/ShapeGroup/kimera-frontend-framework/master/depot/smallban.concept.jpg)

&nbsp;

---

&nbsp;

# BASIC CONCEPTS TO KNOW

&nbsp;

---

&nbsp;

### ░░  wide and partial elements 

The framework is structured in such a way as to eliminate any potential margin or padding entered by the native browser that hosts it in a "fill object" optic (similar to that of adobe indesign, figma or sketch). Beyond this it is to be considered that the reset directly sets the elements for their final use.

All this means that each tag has its own specific layout property applied directly by the reset of the framework ensuring extreme stability.

The reset provides that the divs, the headers, the sections and other native block structural elements are wide elements, that is... they will occupy the whole available section.

**div, header, hgroup, aside, article, canvas, frameset, iframe, main, section, article, footer, form, details, picture, iframe, the table and images** is all full wide block element and create a new line each time they are expressed.

If you put an element in them (excluding span), that element will tend to have the same identical properties... that is, it will occupy the maximum available space.

This particular approach, combined with the grids, allows you to set your layout as a "meter of windows" where each box has its specific location and each element can be centered and easily adapted.

The **span**, on the other hand, is left as an element partial.<br> 
Since v 2.7 the span has changed towards flex. This will ensure that you always center the elements while keeping their line, size and occupation constant and proportionate.<br>

"div" and "span" alternate building a dynamic layout for on every need.<br>
A practical example of their use is included in the basic theme tester downloadable here on github.


In this example we can better understand their phrasing:  [[✱ Wide&Parts](https://shapegroup.github.io/kimera-tester/concept.html)] &nbsp;&nbsp;_{use ctrl/⌘+click}_

&nbsp;
---
&nbsp;


### ░░ text and articles management
Another important issue to keep in mind is the management of texts and articles.

Remember that for this framework "text and layout" are two different things.

If you place a list in a text element (article) it will be in one way, vice versa in a layout element it will be in another.

To understand better and in a practical way, look at the [[✱ online tester](https://shapegroup.github.io/kimera-tester/text.html)].

&nbsp;
---
&nbsp;

### ░░ .mode-web & mode-app
"mode-x" is the system with which the framework determines if the layout of  viewports main will be oriented to the app. software or the native web

Since version 2.7 it has replaced the viewport-x class with a new mechanism to the advantage of stability and portability between the various types of devices (web, android, apple, other).

The topic was discussed in this section: [[✱ Viewport](https://github.com/ShapeGroup/kimera-frontend-framework/wiki/VIEWS)]


&nbsp;
---
&nbsp;

### ░░ recall a function of framework

In some cases it will be necessary to restart some functions of the framework.

At the current version there is a ready-to-use system to perform this action when needed: the reload.<br>
Using the reload is extremely simple:

```
ui.reload("NameOfFunction")
```

The current functions that can be restarted are:

<b>condingtag</b> &nbsp;&nbsp; <b>absolute</b> &nbsp;&nbsp; <b>checksize</b> &nbsp;&nbsp; <b>scrollers</b> &nbsp;&nbsp; <b>snaps</b> &nbsp;&nbsp; <b>anchors</b> &nbsp;&nbsp; <b>cards</b> &nbsp;&nbsp; <b>paginations</b> &nbsp;&nbsp; <b>tab-x</b> &nbsp;&nbsp; <b>tab-y</b> &nbsp;&nbsp; <b>spoilers</b> &nbsp;&nbsp; <b>videobox</b> &nbsp;&nbsp; <b>audiobox</b> &nbsp;&nbsp; <b>grid-y</b> &nbsp;&nbsp; <b>buttons</b> &nbsp;&nbsp; <b>warning</b> &nbsp;&nbsp; <b>outbox</b> &nbsp;&nbsp; <b>parallax</b> &nbsp;&nbsp; <b>autocrop</b> &nbsp;&nbsp; <b>fitheight</b> &nbsp;&nbsp; <b>fitup</b> &nbsp;&nbsp; <b>flanges</b> &nbsp;&nbsp; <b>grabs</b> &nbsp;&nbsp; <b>effectors</b>

&nbsp;
---
&nbsp;

### ░░ Get values of framework


The framework aims to manage practically all possible layouts and ui.
Although it is at an early stage it is already possible to retrieve some of the values ​​directly from the framework object: "ui"
here is a practical example:

```
ui.loaderslist[theindexinpageofbox]
```

At present it is possible to recover: *warning*, *loaderslist*, *draganddrop*

&nbsp;
---
&nbsp;

### ░░ Debug helper

The framework will automatically return any anomalies trying to group them logically.

The output is similar to this:
```
:: [⚠ ui alert]: Title of section
    ⮑ the problem description and information
    ⮑ Link on reference page if necessary
    ⮑ html tag or object if necessary`
```

&nbsp;

<br><br>

---

&nbsp;

## Prev Step<br />
The views types. The topic: [[views]](https://github.com/ShapeGroup/kimera-frontend-framework/wiki/VIEWS)

## Framework basic concepts<br />
The document loader or lazy an element. The topic: [[loader & lazy]](https://github.com/ShapeGroup/kimera-frontend-framework/wiki/LOADER&LAZY) 