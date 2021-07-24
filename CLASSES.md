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

![](https://raw.githubusercontent.com/ShapeGroup/kimera-frontend-framework/master/depot/smallban.classes.jpg)

&nbsp;

---

&nbsp;

# ALL CLASSES OF FRAMEWORK

**(⌘+F and find)** // **Find here the fastest help on the class you have doubts about.**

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

### ░░ .loader, .spinner-box, _self
The loader is a flow element of the page loading system.
It activates a fadein on a specific color -> analyzes the link or action -> changes the page. When new page is ready the loader is the first element to activate the chosen color... Passed X seconds (decide you through the spinner) activates a loading icon. When the load is completed, it will fade out and show the viewports.

```
    <body>

        ...viewport & contents...

        <div class="loader active">
            <span class="spinner-box">
                <div class="yourspinner">
                    // it is good practice to save your spinner in the theme folder
                    // remember to synchronize the color of the loader with that of the page
                </div>
            </span>
        </div>

    </body>
```

Another important setting is the _"loader-out"_. It is possible to activate the page out at each link using the **target="_self"** attribute. This particular creates a smooth transition between pages (in-out).

```
  <a target="_self" href="MyInnerPageUrl">MyInnerPage</a> 
```

At the click the loader will reappear without the spinner and after 270ms will pass to the new page (where the new loader will be ready)

_A cordova\phonegap tips_
Into config.xml : `<preference name="BackgroundColor" value="#YOURCOLORPAGE&LOADER" />`

_Note:_
> from v 2.5.3-5 ajaxstatus check is deprecated

&nbsp;

### ░░ .lazy & loader

If the standard loader loads the basics of the document while keeping it hidden, the [[✱ lazyload](https://shapegroup.github.io/kimera-tester/loader.html)] load and import all other parts of dom. That's not only acts as a magic cloth as things load (see images and videos) but can also load txt, html and more elements within the page.

Here's how to include a small file or data inside your page (with this same system we loaded the side menus and some small non-SEO clutter on this page) :

```
   <div class="lazy"><div data-src="./my-sub-element-of-page.html"></div></div>
```

To keep in mind: being a system designed for the document it is valid for small things but it is absolutely not to be compared to an include php side or a server side includeer.

The lazy loading system is used in many cases... but the logic is in any case the same.

other exemple:

```
<div class="lazy autocrop ratio-[16:9]">
    <img data-src="...">
</div>

<div class="lazy">
    <div class="videobox-[player] ratio-[16:9] radius-medium">
        <video src="...."></video>
    </div>
</div>

//or with experimetal social inclusion:
<div class="lazy">
    <div class="videobox-[social] ratio-[16:9] radius-medium settings-[clearui,autostartstop]">
        <video src="https://www.facebook.com/...."></video>
    </div>
</div>
```

&nbsp;
---
&nbsp;

### ░░ .paginator (js basic pagination preset)

This release is a pager prototype under development. Although it works, there are plans and room for improvement that will soon be applied.
View exemple into [[✱ tester](https://shapegroup.github.io/kimera-tester/paginator.html)]

The code:
```

<!--your products wrapper-->
<div>

     <div class="align-[center] sticky-top">

        <!--paginator controller-->
        <span class="paginator" data-settings="[ target:paginationtest, perpage:24 ]">

            <a class="first">⬖</a>
            <a class="prev">❮❮</a>
            <span class="list">
                <!--auto-poulated-->
            </span>
            <a class="next">❯❯</a>
            <a class="last total"> ⬗</a>

        </span>

    </div>

    <!--paginator target grid-->
    <div id="paginationtest" class="grid-x">

            
        <!-- 
            print your data here
            exemple:

            <div class="box-[33-33-50] border-02">00</div>
            <div class="box-[33-33-50] border-02">01</div>
            <div class="box-[33-33-50] border-02">02</div>
            <div class="box-[33-33-50] border-02">03</div>
            <div class="box-[33-33-50] border-02">04</div>
            ....

        -->

    </div>
</div>
```

&nbsp;
---
&nbsp;

### ░░  outbox type (modal)
The outboxes are pop-up panels, which can contain information, structures, menus and modal, applicable to the document.

They are placed as last after the viewports and recalled via a link from the special target.

```
    ...everyware inside a viewport...

       <a target="outbox#NAMEOFOUTBOX">

    ...outside a viewport...
       
       <div class="outbox" id="NAMEOFOUTBOX">
           <div class="side-center">
               Contents...
           </div>
       </div>
```

as it is easy to notice, the autboxes have a direction:

```
       <div class="outbox" id="NAMEOFOUTBOX">
           <div class="side-center"> ... </div>
       </div>

       <div class="outbox" id="NAMEOFOUTBOX">
           <div class="side-right"> ... </div>
       </div>

       <div class="outbox" id="NAMEOFOUTBOX">
           <div class="side-left"> ... </div>
       </div>

       <div class="outbox" id="NAMEOFOUTBOX">
           <div class="side-bottom"> ... </div>
       </div>

       <div class="outbox" id="NAMEOFOUTBOX">
           <div class="side-top"> ... </div>
       </div>
```
- "outbox" is basically the overlay panel;<br />
- "side-" is the modal that appears;<br />
- the contents (any) were placed inside.

&nbsp;
---
&nbsp;

### ░░  dialog type (modal)
Dialogs are native browser popups and html tags.
Not being able to access the native or have a good backward compatibility for the tag, the only real solution was to create a specially designed function.

In all, there are three methods: alert, prompt, confirm [[✱ see it on tester](https://shapegroup.github.io/kimera-tester/dialog.html)]

The technique is always the same and consists of a start function with options and a simple return callback: 

```
ui.warning( null || optionobject, callback => { console.log("result is ", callback) })
```

To be more specific, therefore, there is a "warning" function within the framework that emulates, almost in all, the original versions.
> Note: The system has been designed in such a way that if you tried to clear the warning panel, it would forcefully reappear. 
See it into details:

```
ui.warning({

    type:'alert',
    content:'Hello dev!'

}, result => {

    console.log(result);

    //continue/do...

})
```

```
ui.warning({

   type:'confirm',
   content:'Hello dev!',
   accept:'yes',
   decline:'no'

}, result => {

    console.log(result);

    //continue/do...

})
```

```
ui.warning({

   type:'prompt',
   content:'Hello dev!',
   placeholder:'write your test data here',
   accept:'YES, I UNDERSTEND',
   decline:'NO, DECLINE' 

}, result => {

    console.log(result);

    if (!result) //continue/do for decline...
    else         //continue/do for accept...

})
```

&nbsp;
---
&nbsp;

### ░░  popover (tooltips)

Simple hover/click customizable tooltips [[✱ see it on tester](https://shapegroup.github.io/kimera-tester/tooltips.html)]<br>
Up, left,right,down is the, oblivius, variants.

```
<p> .... <span class="popover-up" data-text="amet"> <i>this is a hover popover into text :D</i> </span> .... </p>
```
```
<span class="popover-up">
    <div>
        <p>  This is a click and complex popover exemple <a href="#">content</a> </p>
    </div>
    <p>CLICK ME! THIS IS MY POP!</p>
</span>
```

&nbsp;
---
&nbsp;


### ░░ .grid- \ .gap- \ .col- \ .box-

You can see in action on [[✱ tester](https://shapegroup.github.io/kimera-tester/grids.html)] 

grid-x: Create a linear grid;<br />
grid-y: Create a masonry grid;<br />

Use "box-XX" class for create a content container of grid system.
Use "gap-XX" class for create a space for sub "box-XX" elements for the size.

_role of box rows number: only number to 01 to 100 (is %) and the concat is:
"boxsizedon-[monitorandtv-desktopandtablet-smalldevice]"_

#### **grid-x:**
The "X" grids of the framework are a succession of boxes. There is no "row" here, the system wraps the box according to the sections chosen.

For example, if we set three boxes with `"box-[33-33-33]"` we would have 3 columns, all 3 large ones a third of the container. In the same way, if we set the box with `"box-[33-50-100]"` we would have 3 columns on the desktop devices, on the 2 column mid-devices, on the 1-column (monolithic boxes) smartphones.

Exemple:

```
    <div class="grid-x gap-10"> //grid linear whit 10px of gap on cell

        <div class="box-[33-50-100]"> 
            // 33% on monitors, 50% on 4:3, 100% on mobile
        </div>

        <div class="box-[auto-50-100]">
            // auto size on monitors, 50% on 4:3, 100% on mobile
        </div>

        <div class="box-[33-hide-hide]">
            // 33% on monitors, hide on 4:3 and mobile
        </div>

        <div class="box-100">
            // always wide
        </div>

    </div>
```
Layout exemple for direct tag mode:

```
    <div class="grid-x gap-10">

        <aside class="box-[33-50-100]">
            ...
        </aside>

        <main class="box-[auto-50-100]">
            ...
        </main>

        <footer class="box-100">
            ...
        </footer>

    </div>
```

_NOTE: autoheight class is deprecated;_

#### **grid-y**

Grid-y works like a sister, but unlike the latter it creates a masonry, that is a set of boxes managed by vertical columns.

In this case the columns of the grid will be declared and the boxes will be automatically balanced (so they do not have a declared size but based on the number of columns). The calculation of the disparity of heights will also automatically occur, thus creating the cascading effect in "pinterest style".

Here is an structure example:

```
    <div class="grid-y col-[04-03-01] gap-10">

        <div class="box"> ...  </div>
        <div class="box"> ...  </div>
        <div class="box"> ...  </div>

    </div>
```

#### **grids to grids - vertical and split design**
We often find ourselves having to split boxes vertically starting from classic layouts. For example, we might want a large box on the left and place others on the right side ... vertically.
How you do it?

There are several framework approaches:

*  We can create two 50% boxes with grid-x. Then, in the second box, create another grid-x with two 100% boxes.
To equalize them, in this case, we will have to help ourselves with the classes forcedmaxheight, maxheight or autostretch  and the result would not always be satisfactory.

*  use grid-y. These grids were created both to create unparalleled pinterest style (masonry) frames and to split box layouts, or inside grid-x boxes, verticalizing and parifying automatically.

Exemple:

```
  <div class="grid-x">
    <div class="box-[50]">
      <div style="height:300px;">
        <p>1^ box... height 300px</p>
      </div>
    </div>
    <div class="box-[50]">
      <div class="grid-y col-[01] maxheight ">
        <div class="box">
          <p>box parified (height = 100px)</p>
        </div>
        <div class="box">
          <p>box parified (height = 100px)</p>
        </div>
        <div class="box">
          <p>box parified (height = 100px)</p>
        </div>
      </div>
    </div>
  </div>
```

&nbsp;

### ░░ .autostretch
autoset will try to center or justify the main content of a grid.

```
   <div class="grid-x autostretch"></div>
```

> autoset is deprecated from 2.8

&nbsp;

### ░░ .maxheight \ .forcedmaxheight

are two simple attribute classes to combine with any element.
maxheight define the css at height: 100%.
forcedmaxheight forces min, max and height to 100%;

```
   <div class="... forcedheight"></div>
   <div class="... maxheight"></div>
```

&nbsp;
---
&nbsp;


### ░░ .space- and pad-
Create a basically inner padding via media-query (only number 05,10,15... to 100), [[✱ see on tester](https://shapegroup.github.io/kimera-tester/spaces.html)].
In proportional percentage:
```
    media-query call
    <div class="space-[xx-xx-xx]">
        ...
    </div>

    static
    <div class="space-[xx]">
        ...
    </div>
```

In fixed pixel:
```
    media-query call
    <div class="pad-[xx-xx-xx]">
        ...
    </div>

    static
    <div class="pad-[xx]">
        ...
    </div>
```

&nbsp;

in some cases space and grid squabbles. It is advisable to know that space has, as an alternative to 00, the none

```
    <div class="space-[100-50-none]"> ... </div>
```

&nbsp;
---
&nbsp;

### ░░ .scroll- & hide-bar-
Create a scrollable elements [✱ see on tester](https://shapegroup.github.io/kimera-tester/tester.scrollers.html).
Via mouse scroll these elements are self-managed for the horizontal scroll. When a box has scroll-x and scroll with the wheel, the framework will invert the mouse axis by scrolling horizontally as if it were vertical.

```
    <div class="scroll-y>
        ...
    </div>

    <div class="scroll-x">
        ...
    </div>

    or...

    <div class="hide-bar-y">
        <div class="scroll-y">
            ...
        </div>
    </div>

    <div class="hide-bar-x">
        <div class="scroll-x">
            ...
        </div>
    </div>
```

&nbsp;
---
&nbsp;

### ░░ .snap-
Another method for scrolling content is the snap [[✱ see more on tester](https://shapegroup.github.io/kimera-tester/snaps.html)].<br>
Taken from the concept of the mode-app, these elements have everything you need to create a basic carousel, a google-style link list or any other system with draggable slide content.<br>
<br>
Snap-x and snap-y uses the same system that you can see in the galleries of many apps. All drag of the first element shakes the second one by its side and so on ... creating a chain of self-centering boxes.
<br><br>

Its new structure:

```
<div class="snap-x">

    <span class="snaplabels">

        <span>[caption or title 01]</span>
        ...

    </span>

    <div class="snaptype-wide"> //or block
        <div class="snaps">

            <div>
               ...contents page 01
            </div>
            
            ...

            <div class="lock">
                    ...lock contents
            </div>

        </div>
    </div>

    <span class="dots"></span>

    <a class="prev"><b> <- </b></a>
    <a class="next"><b> -> </b></a>

</div>
```

Let's analyze its parts:

- If _snap-x or y_ determine the horizontal or vertical orientation, _snaptype-wide or blocks_ determine the type of slide.<br>&nbsp;<br>In the first case, each snaps element will be 100%, in the second, it will respect the sizes you have given it (or those that have the content natively) and the contents line up in the center of the slider.

- Through _snaplabels_ it is possible to define a series of reference labels with automatic scrolling.<br>If you wish, you can "lock" the view to avoid scrolling beyond that point (_Note: the stop is valid only on the applied box, not on all starting from that)_..
<br>&nbsp;<br> 
keep in mind that snaplabels is a modal structure very similar to absolute.<br>
Depending on the linked parameter, it positions itself on a specific point of the snapper.<br>
currently its placements are: "snaplabels-top","snaplabels-top-center","snaplabels-bottom","snaplabels-top-center", "snaplabels-left","snaplabels-left-center","snaplabels-right","snaplabels-right-center".<br>
<br>
when centered, the labels align to the center of the slider. Conversely, they line up to the left.

- .dots and steps is an additional element that creates user friendly reference dots or... steps.

- .prev and .next are the two navigation elements (optional)

- lastly you are wondering what that "snaps" class is. Know that it is a pivot and much more. With it which the system determines where the center is and understands if, when dragging, you are proceeding or regressing, where the alignment and other small things fall ... nothing that, however, is close to the theme and what you will touch :) right?

Dragging the cells corresponds to the sliding of each element in snaplabels but, unlike the "viewport modality", clicking or dragging a label, however, nothing will happen.

it is possible to scroll the elements automatically after N milliseconds using the attribute class autosnap-[N]


```
 <div class="snap-x autosnap-[3000]"> ... </div>
```

&nbsp;
---
&nbsp;

### ░░ .float-

Basically floating manager.
[[✱ see more on tester](https://shapegroup.github.io/kimera-tester/positions.html)]

```
    <div class="float-group">
        <div class="float-left"> ... <div>
        <div class="float-right"> ... </div>
    </div>
```
&nbsp;
---
&nbsp;


### ░░ .absolute- , fixed- and sticky- positions
Simple way for position of element respect his father if absolute, into page if it fixed or in stiky style if depened of scroll.
[[✱ see more on tester](https://shapegroup.github.io/kimera-tester/positions.html)]

```
    absolute:
    <div //in absolute, if it isn't relative, it becomes after a check via js>

        <div class="absolute-left"> ... </div>
        <div class="absolute-top"> ... </div>
        <div class="absolute-center"> ... </div>
        <div class="absolute-bottom"> ... </div>
        <div class="absolute-right"> ... </div>

         and relative combos...

        <div class="absolute-top-left"> ... </div>
        <div class="absolute-top-right"> ... </div>
        <div class="absolute-center-left"> ... </div>
        <div class="absolute-center-right"> ... </div>
        <div class="absolute-bottom-left"> ... </div>
        <div class="absolute-bottom-right"> ... </div>

    </div>

    fixed:
    <div class="fixed-top"> Stiky 01 </div>

    stiky:
    <div class="sticky-top"> Stiky 01 </div>
```

&nbsp;
---
&nbsp;


### ░░ .fit-
fit-up : overlaps an elemente to the previous one.

```
    <div> ...main box </div>
    <div class="fit-up"> overlapped on the previous box </div>
```

fit-height : overlaps an elemente with respect to his father.

```
    <div> // the base box
        <div class="fit-height">
            overlapped on the father box
        </div>
    </div>
```

&nbsp;
---
&nbsp;

### ░░ .checksize
It is a simple js system that verifies if an element, in a lower resolution, bursts from the page.
"table, code, pre, output" whit min-width native automatic checksize.

_note: table, pre and code are already checksize_

exemple:

```
    <div class="checksize">...</div>
```

&nbsp;
---
&nbsp;

### ░░ .gpuboost
Class used by the framework to set fps and type of standard animation forcing the use of the gpu.
If you are going to use it, remember that it will necessarily be deactivated (deleted by the html) when the css animation is finished.
```
   <x class="gpuboost animationclassname"></x>
```

&nbsp;
---
&nbsp;

### ░░ .limiter-
Limits the interface via media-query inside a viewport.
Since v 2.7 we have tried to find a new compromise between mobile, desktop and large screen sizes.
<br><br>
The current state the cuts is:<br>
- \< 900px (mobile/tablet)
- \< 1920px (tablet/desktop)
- \> 1920px (big monitor/big tv)

beyond this we have made available a particular limit that only comes into operation if an unacceptable layout threshold is exceeded: "limiter-over2k". We advise you to use it to create a containment cage if the site becomes excessively wide.

```
    <div class="limiter-mobile">
        Cut on mobile resolution
    </div>

    <div class="limiter-desktop">
        Cut over 1366 desk resolution
    </div>

    <div class="limiter-bigscreen">
        Cut for 21" resolution
    </div>

    <div class="limiter-over2k">
        Cut over 2k resolution
    </div>

    <div class="limiter-all">
        Auto cut
    </div>
```

&nbsp;
---
&nbsp;

### ░░ viewon-

> NOTE: .on- is deprecated, now is "viewon".

from v 2.7, after several tests, the modal class "viewon- [xxx-xxx-xxx]" was introduced.<br>
Its job is to display or hide an element based on the resolution cuts.<br>
An exemple:
```
    <div class="viewon-[off-off-on]"> ... </div>
```
it is simply: displayThisElement-[bigscreen:off, desktop:off, mobile:on!]

&nbsp;
---
&nbsp;

### ░░ .hide .show \ .hidden .visible
Classes dedicated to the change of state hide/show of an element.

```
    hide/show elements:
    <div class="hide"> dsiplay:none; </div>
    <div class="show"> rendered </div>

    visible/hidden elements:
    <div class="visible"> rendered  </div>
    <div class="hidden"> it exists, but not rendered </div>
```

&nbsp;

---

&nbsp;

### ░░ .disabled \ disabled
Make an element not usable.

```

    <div class="disabled" disabled>
       opacity reduced. not cliccable or event
    </div>

```


&nbsp;

---

&nbsp;

### ░░ .status-active,  .status-off and status---
Standard way to targetting a active (or not active) status of animation or element.

```

    <div class="view [status-active]">
       this element is in active status
    </div>

    <div class="view [status-off]">
       this element is in off status
    </div>

    <div class="view [status---]">
       this element have inherit, end or not status
    </div>

```

&nbsp;

---

&nbsp;

### ░░ .card
Clickable box with link or expandable to full screen.

In the clickable version the Card does nothing but check the link inside it. Clicking on the box is like clicking on the link.

You can see it on [[✱ tester](https://shapegroup.github.io/kimera-tester/cards.html)]

The structure:

```

    <div class="card">

        <div>
           your content
        </div>

       <a class="hide" target="_self" href="linkurl"> go to... </a>

    </div>

    or more complete:

    <div class="card">

        <div>

          <div class="autocrop" style="height:300px;">
             <img src="imageonbackground.jpg" alt="" />
          </div>

          <span class="absolute-center align-center">
             <img src="open.svg" height="100" width="100" alt="" />
          </span>

        </div>

        <a class="hide" target="_self" href="linkurl"> go to ? </a>

    </div>

```

In the version with content expandable to the click the Card will expand covering the entire screen. If the "auto-hide-show" attribute is present in its contents container, all the first "hidden" contents of the latter will appear automatically and sequentially to the expansion, vice versa, will collapse when it is closed.

The structure:

```

    <div class="card">

        <div class="expansive">
           your content
        </div>

    </div>

    or more complete:

    <div class="card">

       <div class="expander">

           <div class="mask">

                <!-- close button -->
                <a style="width:25px; height:25px;" class="close absolute-top-right bkg-01 texttone-03">✖</a>

                <!-- banner of box -->
                <div class="autocrop" style="height:30vh;">
                    <img src="..." alt=" " />
                </div>

                <!-- contents group -->
                <div>

                    <h3 class="textsize-03">
                        My Expansive Card!
                    </h3>

                    <p class="card-summary">
                        The contents box will appear and disappear with the expansion of the card
                    </p>

                    <div class="card-content">


                        <!-- full contnets -->
                        <div class="pad-[05] border-02">
                            <div class="hide-bar-y" style="max-height:50vh">
                                <div class="scroll-y">
                                    <div class="textgroup">

                                        <p>from hidden to show</p>

                                        <p> .... </p>
                                        <p> .... </p>
                                        <p> .... </p>
                                        <p> .... </p>

                                   </div>
                               </div>
                           </div>
                       </div>


                    </div>
                </div>
            </div>

        </div>

    </div>

```

Remember that to animate at will you can use the [Effector](https://github.com/ShapeGroup/kimera-frontend-framework/wiki/API-::-EFFECTOR) or refer to the active and off classes that appear based on standard animations.

However... it must be considered that, due to their particular animation (it is not possible to change from position: relative to posion: fixed with the classic css techniques) for the cards there are also "activation" and "deactivation". It may therefore be convenient to point to both in this way:

```

_(attention: the css will soon be aligned with the standard. check out these nomenclatures later.)_

.card>.[status-active],
.card>.transition
{
 property on opening
}

.card>.[status-off],
.card>.deactivation
{
 property on closing
}

```



&nbsp;

---

&nbsp;

### ░░ .tabs-
Dynamic tabbed elements. [[✱ see model on tester](https://shapegroup.github.io/kimera-tester/tabsnspoiler.html)]<br>
tabs-x: create a linear tabs;

```

<div class="tabs-x">

    <div class="title">

        <p>TAB NAME</p>

        <nav>
            <a> tab selector 1 </a>
            <a> tab selector 2 </a>
            <a> tab selector 3 </a>
            <a class="close [status-active]">✖</a>
        </nav>

    </div>

    <div class="mask">

        <div class="mask">
            <div class="wrap">
                ....
            </div>
        </div>

        <div class="mask">
            <div class="wrap">
                ....
            </div>
        </div>

        <div class="mask">
            <div class="wrap">
                ....
            </div>
        </div>

        <div class="mask">
            <div class="wrap">
            </div>
        </div>

    </div>

</div>

```

tabs-y: create a vertical tabs;

```

<div class="tabs-y">

    <div class="title">
        <p> tab selector 1 </p>
        <a class="close">✖</a>
    </div>

    <div class="mask">
        <div class="wrap">
           ....
        </div>
    </div>

    <div class="title [status-active]">
        <p> tab selector 2 </p>
        <a class="close">✖</a>
    </div>

    <div class="mask">
        <div class="wrap">
           ....
        </div>
    </div>

    <div class="title">
        <p> tab selector 3 </p>
        <a class="close">✖</a>
    </div>

    <div class="mask">
        <div class="wrap">
           ....
        </div>
    </div>

</div>

```

&nbsp;

---

&nbsp;

### ░░ .spoiler
Very similar to tabs, spoiler is a toggle (hide/show) collapser.
[[✱ see model on tester](https://shapegroup.github.io/kimera-tester/tabsnspoiler.html)]<br>

A little exemple:

```
  //spoiler-line if you wont a single wide line (smoothed details alternative)
  //spoiler-tree if you wont a neasted spolers (folders navigation style)

  <div class="spoiler-line">

    <div class="title">
        <p> <i class="icon"><svg ..."/></i> MY FOLDER </p>
    </div>

    <div class="mask">
        <div class="wrap">
            .....
        </div>
    </div>

</div>
```

A little extra:
```
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 512 512"><g><path d="M256,0C114.618,0,0,114.618,0,256s114.618,256,256,256s256-114.618,256-256S397.382,0,256,0z M256,469.333 c-117.818,0-213.333-95.515-213.333-213.333S138.182,42.667,256,42.667S469.333,138.182,469.333,256S373.818,469.333,256,469.333 z"></path><path d="M228.418,134.248c-8.331-8.331-21.839-8.331-30.17,0c-8.331,8.331-8.331,21.839,0,30.17L289.83,256l-91.582,91.582 c-8.331,8.331-8.331,21.839,0,30.17c8.331,8.331,21.839,8.331,30.17,0l106.667-106.667c8.331-8.331,8.331-21.839,0-30.17 L228.418,134.248z"></path></g></svg>
```

&nbsp;
---
&nbsp;

### ░░ .progress-

Basic css presentage progress bar.

```
<div class="progress-[00]"><!--bar upgrade--></div>
```

&nbsp;
---
&nbsp;

### ░░ .text-group & .period _(a text periods or text elements group)_
read more on  [[text management on tester ✱](https://shapegroup.github.io/kimera-tester/text.html)]
> THIS SECTION IS DEPRECATED FROM 2.8.X, ACUALLY textgroup CLASS IS ONLY EXTRA INTO THEME.CSS

&nbsp;
---
&nbsp;

### ░░ .align- & text-
dynamically align via media-query.

A align move boxes around a space.
B text move text align.

```

    <div class="align-[left-right-center]">
        <p> this tag is moved on left-right-center</p>
    </div>

    // or single:
    <div class="align-[center]">
        <p> this tag is moved on center </p>
    </div>

    // or for text alignment:
    <div class="text-[center]">
        <p> this text is align on center </p>
    </div>

```

&nbsp;
---
&nbsp;

### ░░ .ellipsis , ellipsis-child-[N]

Simple truncator of sentences "for that singular line".
read more on  [[text management on tester ✱](https://shapegroup.github.io/kimera-tester/text.html)]

```
    <p class="ellipsis"> Lorem ipsum dolor sit amet ... <p>
```

Use ellipsis-child for sub box.<br>
ellipsis-child now has an attribute that allows you to truncate the text contained in any box on multiple lines (from 1 to 50):

```
    <div class="ellipsis-child-[4]"> //4 lines max
        <p>
            Lorem ipsum dolor sit amet
            Lorem ipsum dolor sit amet
            Lorem ipsum dolor sit amet
            Lorem ipsum dolor sit amet ...
        <p>
    </div>
```

> _Note: compared to all the others, it does not have the rule of writing the numbers in 01,02,03._

&nbsp;
---
&nbsp;

### ░░ List type
In the framework, everything that is not inserted in a "text" context (text-group or period or p or native text elements) is layout. In fact the "ul" and "ol" can change appearance from a simple bullet-based list to different types of menus / lists.

read more on  [[text management on tester ✱](https://shapegroup.github.io/kimera-tester/text.html)]

Exemple:

```

   // layout list - wide mobile blocks

    <div>
      <ul>
        <li> CONTENT... </li>
        <li> CONTENT... </li>
        <li> CONTENT... </li>
      </ul>
    </div>

   // layout list - top menu style

    <span>
      <ul>
        <li> CONTENT... </li>
        <li> CONTENT... </li>
        <li> CONTENT... </li>
      </ul>
    </span>

```

Almost same code, completely different results.

In the same way if placed in a _text-group_ or _period_ they would become classic dotted text lists.

> note: In any case, to create a good menu, test the example available on the basic theme.

&nbsp;
---
&nbsp;

### ░░ image, picture, crop resolutions & .autocrop
read more on [[image management on tester ✱](https://shapegroup.github.io/kimera-tester/images.html)]

```

    // centering and crop images
    <div class="autocrop" style="heigth:XXXpx;">
        <img src="url" alt="" />
    </div>

    / or better:
    <picture class="autocrop" style="heigth:XXXpx;">
        <img src="url" alt="" />
    </picture >

    // hide/show image elements via media-query
    <picture>
        <img class="max-resolution" src="url" alt="" />
        <img class="medium-resolution" src="url" alt="" />
        <img class="small-resolution" src="url" alt="" />
    </picture>

    or...
    <picture class="autocrop" style="heigth:XXXpx;">
        <img class="max-resolution" src="url" alt="" />
        <img class="medium-resolution" src="url" alt="" />
        <img class="small-resolution" src="url" alt="" />
    </picture>

```

&nbsp;
---
&nbsp;

### ░░ icons
The framework handles icons in several ways: as text, as an image and as an animation.

A useful model of the result obtained can be found in the [[tester ✱](https://shapegroup.github.io/kimera-tester/icons.html)]

An exemple of icon management:

```
// static exemple
<i class="icon">
    <img src=.... />
</i>

// or if you wont animate or svg
<i class="icon myanimation">
    <svg viewBox="0 0 25 25" xmlns="http://www.w3.org/2000/svg"><path ....></path></svg>
</i>
```

It is to be made known that:
A) the framework does not natively manage third-party animations
B) even if this is already applicable, buttons have a more specific icon system


&nbsp;
---
&nbsp;

### ░░ videobox
Different types of classes dedicated to video type this css ratio options.
You can see more pratical exemple on: [[✱ TEST OF HTML VIDEOS](https://shapegroup.github.io/kimera-tester/video.html)]

all ratio types in framework: [1:2],[1:1],[2:1],[21:9],[16:9],[9:16],[8:5],[3:2],[4:3]

**standard html player**
```
<video playsinline muted controls type="video/mp4" src="..." poster="..."></video>
```

**customizable player:**
```
<div class="videobox-[custom] ratio-[16:9]">

    <video playsinline muted type="video/mp4" src="..." poster="..."></video>

    <div class="display">

        <div><p> Video Title </p></div>

        <div>
            <span class="maximized [status-off]"></span>
            <span class="cinema [status-off]"></span>
            <span class="loop [status-off]"></span>
            <span class="play [status-off]"></span>
            <span class="timeline">
                <div class="progress-[00]"><!--buffer--></div>
                <div class="progress-[00]"><!--loaded--></div>
            </span>
            <div class="duration">
                <p>00:00:00 / 00:00:00</p>
            </div>
            <span class="volume [status-50] [status-off]"><div class="progress-[100]"></div></span>
        </div>

    </div>

</div>
```

**background** -> create a videobackground of div
```
<div class="videobox-[background]">
    <video preload playsinline autoplay muted loop type="video/mp4" src="..." poster="..."></video>
</div>
```

**backscreen** -> create a fullscreen page video
```
<div class="videobox-[backscreen]">
    <video preload playsinline autoplay muted loop type="video/mp4" src="..." poster="..."></video>
</div>
```

**social** -> an experimental a rapid way for include open social video (for mode exemple see the tester)
```
<div class="videobox-[social] ratio-[16:9]">
   <video src="...."></video>
</div>

types of url accepted:
- https://www.youtube.com/watch?v=NVb5GV6lntU
- https://www.facebook.com/KimeraFramework/videos/2818375501782136
- https://instagram.com/p/vNquyLpjaZ/
- https://vimeo.com/169320822
```

&nbsp;
---
&nbsp;

### ░░ .audiobox 
From v 2.8.x there is the possibility to manage the audio players in a customizable way [[✱ Check the tester](https://shapegroup.github.io/kimera-tester/audio.html)] . This is the most complex structure you can currently reference (but you can do better):

```
<span class="audiobox">

    <audio type="audio/mpeg" preload muted src="..."></audio>

    <figure><img src="..."/></figure>

    <div class="display">

        <hx class="title">Title of audio</hx>
        <p class="descrition">This is a description of records</p>
        <div class="controls">
            <div class="loop"></div>
            <div class="play"></div>
            <div class="timeline"></div>
            <div class="volume"></div>
        </div>
        <div class="duration">
            <p>00:00:00 / 00:00:00</p>
        </div>

    </div>

</span>
```

&nbsp;
---
&nbsp;

### ░░ inner anchors
All anchor scrolls are animated automatically.

```
<a href="#my_section_name"></a> //anchor in a page
<div name="my_section_name"> //smooth scroll on target
       ....
</div> 
```

"top" _(undercheck on 2.8)_ remains the anchor to go back to the top of the page automatically calculating how much time it will take based on what has already scrolled.

```
<body>
    .../viewport...
    <div class="top">
        <img src="icon" alt="on top now" />
    <div>
</body>
```

&nbsp;
---
&nbsp;

### ░░ navs .type- 
The nav types are excellent systems to create "top menu" for the web, software or "tools & option menu" in style photoshop. It only depends on how you love to manage them via custom css

You can see in action on [✱ tester]

all this thanks to the native formatting provided by the framework that automatically equalizes the "slots" (in the example the links) and the "<a href="https://github.com/ShapeGroup/kimera-frontend-framework/wiki/API-::-CLASSES#-flange-">flanges</a>" that activate (if you have them)

&nbsp;

type-x = standard linear autospaced menu asset. 

```
    <nav class="type-x">

      <ul>

        <li><a> <img src="..." /></a></li>

        <li>

          <a><img src="..." /></a>

          <div class="flange-bottom"> // wide flange
              content...
          </div>

        </li>

        <li>

          <a> <img src="..." /> </a>

          <span class="flange-bottom" style="width:xxxpx;">  // partial flange
              Content...
          </span>

        </li>

      </ul>

    </nav>

```

type-y = standard vertical autospaced menu asset. 

```

    <nav class="type-y">
      .... equal to previus exemple.
    </nav>

```

### ░░ flange-
Flange is a sub-member of the "<a href="https://github.com/ShapeGroup/kimera-frontend-framework/wiki/API-::-CLASSES#-navtype-">nav type</a>". It is used to generate a flying box that is positioned relative to the link that activates it.

The types of flanges are:

```
  // div = wide flange, span = partial flange
  // -top -right -bottom -left
  <x class="flange-top"> Content... </x> 
```

&nbsp;
---
&nbsp;

## Step by step from start<br />
Install the files and set up the document. The topic: [[from start to...]](https://github.com/ShapeGroup/kimera-frontend-framework/wiki/INSTALL)

## Framework Ui Elements<br />
List and use of all Ui of the framework. The topic: [[viewports Ui]](https://github.com/ShapeGroup/kimera-frontend-framework/wiki/UI-ASSET) 