# **Wiki is under update!!! please wait a few days**# 

***

![](https://i.imgur.com/GGxEqwr.jpg)

&nbsp;

**Quick question? Quick Wiki ...**
# Welcome to the kimera classes wiki

**(Crtl/cmd+F and find)** // **Find here the fastest help on the class you have doubts about.**

***

### PAGE STRUCTURE
Create a primary structure to encapsulate the interface

```
    <!doctype html>
    <html lang="en">

        <head>

            <title> PAGE TITLE </title>

            <!-- METATAG -->
            <meta http-equiv="Content-Type" content="text/html; charset=UTF-8">

            <!-- MOBILE META -->
            <meta name="viewport" content="width=device-width, initial-scale=0.8, minimum-scale=0.8, maximum-scale=1.5, user-scalable=yes, minimal-ui">
            <meta name="HandheldFriendly" content="true">
            <meta name="theme-color" content="#000">
            <meta name="apple-mobile-web-app-status-bar-style" content="#000">
            <meta name="apple-mobile-web-app-capable" content="yes">
            <meta name="mobile-web-app-capable" content="yes">

            <!-- load kimera 2.0 -->
            <link rel="stylesheet"          href="./kimera/core/core.min.css">
            <link rel="stylesheet"          href="./kimera/libs/cssfx/fx.pack.css">
            <link rel="stylesheet/less"     href="./kimera/theme/theme.less">

            <script type="text/javascript"  src="./kimera/libs/less/less.js"></script>
            <script type="text/javascript"  src="./kimera/libs/jquery/jquery.js"></script>
            <script type="text/javascript"  src="./kimera/core/core.min.js"></script>

        </head>

        <body>

            <div class="main-canvas">


                .... all components

            </div>

        </body>

    </html>

```


***

### .MAIN-CANVAS
Main structure for the interface

```
    <body>

        <div class="main-canvas">

            Content of site...

        </div>

    </body>
```

### .OFF-CANVAS-SIDE
Create a side slide box (menu, info, etc...)

```
    <body>

        <div class="main-canvas">

            ...
            <a data-target="demo_left">open my box</a>
            <a data-target="demo_top">open my box</a>
            <a data-target="demo_right">open my box</a>
            <a data-target="demo_bottom">open my box</a>
            ...

        </div>

        <div class="off-canvas-sideleft fx-myfx" id="demo_left"> ... </div>
        <div class="off-canvas-sidetop fx-myfx" id="demo_top"> ... </div>
        <div class="off-canvas-sideright fx-myfx" id="demo_right"> ... </div>
        <div class="off-canvas-sidebottom fx-myfx" id="demo_bottom"> ... </div>

    </body>
```

### .OFF-CANVAS-OVERLAY 
Create a dynamic pop-up structure (modal)

```
    <body>

        <div class="main-canvas">

            ...
            <a data-target="demo_overlay">open my modal</a>
            ...

        </div>

        <div class="off-canvas-overlay fx-myfx" id="demo_overlay"> ... </div>

    </body>
```

***

### DIV
Create a full width box. Stops the inheritance of the previous box.

```
    <div>

        block; width:100%;
        Wide content ...

    </div>

    similar:

    <aside/><main/><article/>
```
### SPAN & .FOLLOW
Create a partial width box. Stops the inheritance of the previous box.

```
    <span>

        inline-block; width:auto;
        partial width content ...

    </span>

    <span class="follow"> inline; width:auto; </span><...no break span follow><...><...>
```

***

### .LIMITER-
Limits the interface via media-query.

```
    <body>

        <div class="main-canvas">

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

                Cut for all resolution

            </div>

        </div>

    </body>
```

***

### .SPACE[xx-xx-xx]
Create a basically space via media-query (only number 01 to 100).

```
    <div class="space[xx-xx-xx]">
        ...
    </div>
```

***

### .FLOAT-LEFT .FLOAT-RIGHT .CLEAR-FIX
Basically floating element.

```
    <div class="float-left">
        ...
    </div>

    <div class="float-right">
        ...
    </div>

    <div class="clear-fix">&nbsp;</div>
```

***

### .SCROLL-
Create a scrollable elements.

```
    <div class="scroll-vertical">
        ...
    </div>

    <div class="scroll-horizontal">
        ...
    </div>
```

***

### .POSITION-
Absolute position element.

```
    <div>

        <div class="position-top"> ... </div>
        <div class="position-center"> ... </div>
        <div class="position-bottom"> ... </div>


        <div class="position-top-left"> ... </div>
        <div class="position-top-right"> ... </div>
        <div class="position-center-left"> ... </div>
        <div class="position-center-right"> ... </div>
        <div class="position-bottom-left"> ... </div>
        <div class="position-bottomright"> ... </div>

    </div>
```

***

### .FIT-
fit-up : overlaps an elemente to the previous one.

```
    <div> main element </div>
    <div class="fit-up"> active element </div>
```

fit-height : overlaps an elemente with respect to his father.

```
    <div> main element </div>
    <div class="fit-height"> active element </div>
```

***

### .TEXT
Create a period or text group.
Note: all sub-elements will follow text formatting.

```
    <article class="text">

        <header>
            <h1>LOREM</h1>
        </header>

        <p>
            Lorem ipsum dolor sit amet, consectetur adipiscing elit. Cras sagittis lacus at vestibulum auctor.
        <p>
        <p>
            Etiam sit amet faucibus massa. Sed eleifend eget nunc lobortis ullamcorper.
            <br />
            Mauris ut ullamcorper arcu. Curabitur imperdiet varius lectus, quis sodales massa fermentum et. Integer laoreet bibendum turpis eu ultricies. Nam at eros sed metus finibus finibus. Proin commodo sem sit amet nisl fermentum, id semper mi blandit.
        </p>

        <img src="url" alt="" />

        <p>
            In vitae imperdiet magna, vel consequat ipsum. Pellentesque dignissim est in suscipit lobortis. Aenean nisl turpis, tempus ut ante vitae, placerat faucibus nunc. Cras viverra libero id purus rhoncus placerat.
        </p>

    </article>
```

### .ALIGN[x-x-x]
dynamically align via media-query.

```
    <div class="text align[left-center-justify]">

        <p>
            Lorem ipsum dolor sit amet, consectetur adipiscing elit. Cras sagittis lacus at vestibulum auctor.
        <p>

    </div>
```

### .ELLIPSIS-
Simple truncator of sentences.
use ellipsis-child for sub box.

```
    <p class="ellipsis">
        Lorem ipsum dolor sit amet, consectetur adipis...
    <p>


    <div class="text ellipsis-child align[left-center-justify]">

        <p>
            Lorem ipsum dolor sit amet, consectetur adipis...
        <p>

    </div>
```

***

### IMG & .AUTOCROP
Create a centered image croped into box.
Have 2 (automatic) sub structure:
  - image-cropping : cage of autocrop.
  - crop-probe : dynamically captures the size of the crop at the resize.

```
    <div>
        <img src="url" alt="" />
    </div>


    <div style="heigth:XXXpx;">
        <img class="autocrop" src="url" alt="" />
    </div>
```

### PICTURE & OPTIONS-RESOLUTION
hide/show image elements.

```
    <picture>
        <img class="max-resolution" src="url" alt="" />
        <img class="medium-resolution" src="url" alt="" />
        <img class="small-resolution" src="url" alt="" />
    </picture>
```

***

### .ON-
Hide or show an element via media-query.

```
    <div class="on-mobile-show"> ... </div>
    <div class="on-mobile-hide"> ... </div>

    <div class="on-desktop-show"> ... </div>
    <div class="on-desktop-hide"> ... </div>

    <div class="on-bigscreen-show"> ... </div>
    <div class="on-bigscreen-hide"> ... </div>
```

***

### .SHOW .HIDE .DISABLE .__ .\_ACTIVE\_ 
Classes dedicated to the change of state hide/show/disabled/active of an element.

```
    hide/show elements:
    <div class="hide"> ... </div>
    <div class="show"> ... </div>

    disabled elements:
    <div class="disabled" disabled> disabled element </div>

    standby/active elements:
    <div class="__"> wait element </div>
    <div class="_ACTIVE_"> active element </div>
```

***

### VIDEO
Classes dedicated to video type.
Note: You can use: local video; youtube video; vimeo video;
Note: ratio-x change ratio of video in different standard format.

player -> simple standard player

```
    <video  class="player ratio-16:9"
            autoplay loop muted
            src="url" >

        <a href="gotovideourl" target="_blank">
            <img src="url" alt="update your broweser!" />
        </a>

    </video>

```

background -> create a videobackground of div


```

    <video  class="background"
            src="url"
            poster="url">

        <img src="url" alt="url of stati background image" />

    </video>

```

backscreen -> create a fullscreen page video


```

    <video  class="backscreen"
            src="url"
            poster="url">

        <img src="url" alt="url of stati background image" />

    </video>
```

### AUDIO
Standard (wide) audio player.

```
    <audio controls>
        <source src="url.ogg" type="audio/ogg">
        <source src="url.mp3" type="audio/mpeg">
        <p>
            Sorry, your browser doesn't support audio elements.
        </p>
    </audio> 
```

***

### .GRID-
grid-linear : Create a linear grid.

note: use "gap-XX" class for create a space for sub box elements.
note: use numbers concatenation for create a media-query cut for sub box elements

role: only number to 01 to 100
role: small-medium-large resolution

```
    <div class="grid-linear gap-10">

        <div class="box[33-50-100]">
            ...
        </div>

        <div class="box[auto-50-100]">
            ...
        </div>

        <div class="box[33-00-00]">
            ...
        </div>

    </div>


    layout exemple:

    <div class="grid-linear gap-10">

        <aside class="box[33-50-100]">
            ...
        </aside>

        <main class="box[auto-50-100]">
            ...
        </main>

        <footer class="box[100-100-100]">
            ...
        </footer>

    </div>
```

grid-vertical : Create a vertical clumns. use this in combination with grid-linear for create a similar basically pinterest layout.

```
    <div class="grid-linear gap-10">
        <div class="box[33-50-100]">


                <div class="grid-vertical">

                    <div class="box[33]"> ...  </div>
                    <div class="box[50]"> ...  </div>
                    <div class="box[auto]"> ...  </div>

                </div>

        </div>

        ...otherbox...

    </div>
```

***

### TABS-
Dynamic tabbed elements.
tabs-linear: create a linear tabs;

```
   <div class="tabs-linear">

        <nav class="align-right">

            <span>

                <p>TITLE</p>

            </span>

            <a> 1 </a>
            <a> 2 </a>
            <a> 3 </a>

            <a title="close">
                [x]
            </a>

        </nav>

        <div>
          Content1 ... 
        </div>
        <div>
          Content2 ...  
        </div>
        <div>
          Content3 ... 
        </div>

    </div>
```

tabs-vertical: create a vertical tabs;

```
   <div class="tabs-vertical">

        <div>
            <p> 1 </p>
        </div>
        <div style="background: #333; padding: 30px;">
           Content1 ... 
        </div>

        <div>
           <p> 2 </p>
        </div>
        <div style="background: #5B5B5B;  padding: 30px;">
           Content2 ... 
        </div>

        <div>
            <p> 3 </p>
        </div>
        <div style="background: #F8F8F8;  padding: 30px;">
           Content3 ... 
        </div>

    </div>
```

***

### .CARD
Dynamic clickable div.

```
   <div class="card">

        <div style="height:300px;">
            <img class="autocrop" alt="" src="backgroundurl.jpg" alt="" />
        </div>

        <span class="position-center align[center]">
            <img src="iconurl.svg" height="80" width="80" alt="" />
        </span>

        <a class="hide" target="_top" href="linkurl"> go to product? </a>

    </div>
```

***

### ANCHOR, TARGET="_TOP" & .PEACK
All anchor scrolls are animated automatically-

```
    <div>
        
        <a href="#my_serction_name"> go to anchor? </a>

    </div>

    ... other ...

    <a name="my_serction_name"></a>
```
> .peack : scroll to top of the page.

```
    <body>

        ...

        <div class="peack">
            <img src="urloficon" alt="go on top!" />
        <div>

    </body>
```
> target="_top" or target="_inside" : make a transition (fade out to fade in) when exit from page to other page of this site.
```
    <a target="_top" href="otherinternalpage" title="go to service page?">
```

***

### NAV.WIDE
Create a linear wide top menu asset.

```
    <nav class="wide">

        <ul>

            <li>
                <a href="#">LOGO</a>
            </li>

            <li>
                <a href="#">MYPAGE</a>
            </li>

            <li class="fx-hover-fade">

                <p>HOVER ME!</p>

                <span class="box-fx">

                    <div class="demostyle"> 
                        <p> 
                            Customize this box with your preferite contents!
                        </p>
                    </div> 

                </span>

            </li>

            <li class="fx-click-fade" data-sets="boxblock">

                <p>CLICK ME!</p>

                <div class="box-fx">

                    <div class="demostyle"> 
                        <p> 
                            Customize this box with your preferite contents!
                        </p> 
                    </div> 

                </div>

            </li>

            <li>
                <a href="#">...</a>
            </li>

        </ul>

        <ul class="position-center-right">

            <li>
                <a>Fb</a>
            </li>

            <li>
                <a>In</a>
            </li>

            <li>
                <a>Yt</a>
            </li>

        </ul>

    </nav>
```

### NAV.SIDE-
Create a sided (left or right) menu asset.

```
   <nav class="side-left align[left]">
        <ul>
            
            <li>
                <a href="#">
                    ....
                </a>
            </li>

            <li class="fx-hover-fade">
                <p>HOVER + span relative</p>

                <span class="box-fx">
                    <div class="demostyle space-20"> 
                        <p> 
                             Customize this box with your preferite contents!
                        </p> 
                    </div> 
                </span>

            </li>

            <li class="fx-click-fade">
                <p>CLICK + div 100%</p>

                <div class="box-fx">
                    <div class="demostyle space-20"> 
                        <p> 
                            Customize this box with your preferite contents!
                        </p> 
                    </div> 
                </div>

            </li>

            <li>
                <a href="#">
                    ....
                </a>
            </li>

        </ul>

    </nav>
```

***
### FX-
Create a custom fx on a dv or dynamic asset.
Note:The standard fx of kimera is "fade" (see other in /kimera/libs/fxpack.css).

Exemple type: 

```
    CONSTRUCION ROLE:
    fx + type + NAME OF CSS ANITION + DELAY(optional)

    <div class="fx-load-fade-250"> 

        on page loaded, after 200ms, animate!

    </div>


    <div class="fx-scroll-fade-250"> 

        on scroll and see, after 250ms, animate!

    </div>


    <div class="fx-hover-fade"> 

        on hover animate the first div.fx or span

        <span class="box-fx">
            EHI! I AM ANIMATED SPAN!
        </span>

    </div>


    <div class="fx-click-fade"> 

        on hover animate the first div.fx or span

        <div class="box-fx">
            EHI! I AM ANIMATED DIV!
        </div>

    </div>


    // remember: div is wide box, span is partial box.
```

***
### BUTTON-
All type of Ui.

```

    GENERAL BUTTON:


    <a class="button-action" target="_blank" href="#"> LINK </a>


    <input class="button-action" type="submit" value="SUBMIT" />


    <input class="button-action" type="reset" value="RESET" />


    <button class="button-action">BUTTON</button>


    <button class="button-action">
        <img src="imgurl" class="before">
        <img src="imgurl">
        <img src="imgurl" class="after">
    </button>


    <select class="button-action after" value="option...">
        <option value="XXX">xxx</option>
        <option value="yyy">yyy</option>
        <option value="zzz">zzz</option>
    </select> 


    <label class="button-text">LABEL</label>


    <input class="button-text" type="text" placeholder="your text" />


    <input class="button-text" type="email" placeholder="your@email.com">


    <input class="button-text" type="search" placeholder="search now">


    <input class="button-text" type="url" placeholder="www.yoursite.com">


    <input class="button-text" type="tel" placeholder="+39 000 00 00 0000" pattern="[0-9]{10}">


    <input class="button-text" type="number" placeholder="1234" min="-10" max="10">


    <input class="button-text" type="time" placeholder="select a time">


    <input class="button-text" type="date" placeholder="select a date">


    <textarea class="button-text">Exemple...</textarea>



    BUTTON ATERNATIVE:


    /// SELECT:

    <div class="button-select fx-click-fade"> 
        <p>select an option...</p>
        <input type="text" value="select an option..." readonly nowrap /> 
        <div class="demostyle">
            <ul> 
                <li>→ AAA</li> 
                <li>→ BBB</li> 
                <li>→ CCC</li> 
                <li>→ DDD</li> 
            </ul>
        </div>
    </div>



    /// OPTIONS:

    <div class="button-dropdown fx-click-fade"> 
        <p>option list...</p>
        <input type="text" value="select an option..." readonly nowrap /> 
        <div class="demostyle" style="width: 350px;">
            <ul> 
                <li>OPTION 1</li> 
                <li>OPTION 2</li> 
                <li>OPTION 3</li> 
                <li>OPTION 4</li> 
            </ul>
        </div>
    </div>



    /// NUMBER:

    <div class="button-number">
        <a>-</a>
        <p>0</p>
        <input type="text" value="0" readonly />
        <input type="number" min="-5" max="5" readonly />
        <a>+</a>
    </div>



    /// DATE

    <div class="button-date fx-click-fade">
        <p>Select a date</p>
        <input type="text" value="Select a date" />
    </div>



    /// SLIDER

    <div class="button-range">
        <input type="range" class="range_slider" name="rangeInput" min="-100" max="100" value="0" />
        <input type="text" class="range_value" name="amount" readonly/>
    </div>



    /// FILE

    <div class="button-file">
        <input type="file" />
        <p class="ellipsis">Upload File</p>
    </div>



    /// CHECKBOX

    <span class="button-checkbox">
        <input type="checkbox" name="testB" />
        <div><!--dot--></div>
    </span>

    <span class="button-checkbox">
        <p class="before"> before text&nbsp;&nbsp;</p>
        <input type="checkbox" name="testC" />
        <div><!--dot--></div>
    </span>

    <span class="button-checkbox">
        <input type="checkbox" name="test0" />
        <div><!--dot--></div>
        <p class="after"> &nbsp;&nbsp; after text</p>
    </span>


    /// RADIO

    <span class="button-radio">
        <input type="radio"" name="test2" />
        <div><!--dot--></div>
    </span>
    <span class="button-radio">
        <input type="radio"" name="test2" />
        <div><!--dot--></div>
    </span>
    <span class="button-radio">
        <input type="radio"" name="test2" />
        <div><!--dot--></div>
    </span>


```

### BUTTON-GROUP
> group of Ui buttons.

```
    BUTTON GROUP

       <span class="button-group">

            ... your buttons assets

        </span>


   //remember: div is wide button, span is partial button.
```

### .CLEARIZED .NOBRODER .NOBKG
Little Mod Ui asset for clear design.
Exemple type: 

```
    <label class="button-text clearized"> 

        this label not have a clear design

    </label>


    <label class="button-text noborder"> 

        this label not have a border

    </label>


    <label class="button-text nobkg"> 

        this label not have a background

    </label>
```

