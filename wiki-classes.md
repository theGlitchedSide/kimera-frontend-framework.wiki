***

(Crtl+F and find)

**Quick question? Quick Wiki ...**
**Find here the fastest help on the class you have doubts about.**

***

### .MAIN-CANVAS
> Create a primary structure to encapsulate the interface

```
    <body>

        <div class="main-canvas">

            Content of site...

        </div>

    </body>
```

### .OFF-CANVAS-SIDE
> Create a side slide box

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
> Create a dynamic pop-up structure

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
> create a full width box. Stops the inheritance of the previous box.

```
    <div>

        block; width:100%;
        Wide content ...

    </div>

    similar:

    <aside/><main/><article/>
```
### SPAN & .FOLLOW
> create a partial width box. Stops the inheritance of the previous box.

```
    <span>

        inline-block; width:auto;
        partial width content ...

    </span>

    <span class="follow"> inline; width:auto; </span><...no break span follow><...><...>
```

***

### .LIMITER-
> Limits the interface via media-query 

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

### .SPACE-
> Create a basically space via media-query (only number 1 to 100).

```
    <div class="space-xx-xx-xx">
        ...
    </div>
```

***

### .ONLEFT .ONRIGHT .CLEARFIX
> Create a basically space via media-query (only number 01 to 100).

```
    <div class="onleft">
        ...
    </div>

    <div class="onright">
        ...
    </div>

    <div class="clearfix">&nbsp;</div>
```

***

### .SCROLL-
> Create a scrollable elements.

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
> Absolute position element.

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
> fit-up : overlaps an elemente to the previous one.

```
    <div> main element </div>
    <div class="fit-up"> active element </div>
```

> fit-height : overlaps an elemente with respect to his father.

```
    <div> main element </div>
    <div class="fit-height"> active element </div>
```

***

### .TEXT
> Create a period or text group. all sub-elements will follow text formatting.
> image-cropping : cage of autocrop.
> crop-probe : dynamically captures the size of the crop at the resize.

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

### .ALIGN-
> dynamically align via media-query.
> options : dynamically alignment of .text elements.

```
    <div class="text align-left-center-justify">

        <p>
            Lorem ipsum dolor sit amet, consectetur adipiscing elit. Cras sagittis lacus at vestibulum auctor.
        <p>

    </div>
```

### .ELLIPSIS-
> simple truncator of sentences.
> options : use ellipsis-child for sub box.

```
    <p class="ellipsis">
        Lorem ipsum dolor sit amet, consectetur adipiscing elit. Cras sagittis lacus at vestibulum auctor.
    <p>


    <div class="text ellipsis-child align-left-center-justify">

        <p>
            Lorem ipsum dolor sit amet, consectetur adipiscing elit. Cras sagittis lacus at vestibulum auctor.
        <p>

    </div>
```

***

### IMG & .AUTOCROP
> Create a scrollable elements.
> image-cropping : cage of autocrop.
> crop-probe : dynamically captures the size of the crop at the resize.

```
    <div>
        <img src="url" alt="" />
    </div>


    <div style="heigth:XXXpx;">
        <img class="autocrop" src="url" alt="" />
    </div>
```

### PICTURE & OPTIONS-RESOLUTION
> hide/show image elements.
```
    <picture>
        <img class="max-resolution" src="url" alt="" />
        <img class="medium-resolution" src="url" alt="" />
        <img class="small-resolution" src="url" alt="" />
    </picture>
```

***

### .ON-
> Hide or show an element via media-query.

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
> classes dedicated to the change of state hide/show/disabled/active of an element.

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
> classes dedicated to video type.
> You can use: local video; youtube video; vimeo video;

```
    <video  class="player ratio-16:9"
            autoplay loop muted
            src="url" >

        <a href="gotovideourl" target="_blank">
            <img src="url" alt="update your broweser!" />
        </a>

    </video>

    <video  class="background"
            src="url"
            poster="url">

        <img src="url" alt="url of stati background image" />

    </video>

    <video  class="backscreen"
            src="url"
            poster="url">

        <img src="url" alt="url of stati background image" />

    </video>
```

### AUDIO
> standard (wide) audio player.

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
> grid-linear : Create a linear grid.
> use "gap-XX" class for create a space for sub box elements.
> use numbers concatenation for create a media-query cut for sub box elements | (only number to 01 to 100) (small-medium-large resolution).

```
    <div class="grid-linear gap-10">

        <div class="box 33-50-100">
            ...
        </div>

        <div class="box auto-50-100">
            ...
        </div>

        <div class="box 33-00-00">
            ...
        </div>

    </div>


    layout exemple:

    <div class="grid-linear gap-10">

        <aside class="box 33-50-100">
            ...
        </aside>

        <main class="box auto-50-100">
            ...
        </main>

        <footer class="box 100-100-100">
            ...
        </footer>

    </div>
```

> grid-vertical : Create a vertical clumns. use this in combination with grid-linear for create a similar pinterest layout.
> use numbers concatenation for create a media-query cut for sub box elements | (only number to 01 to 100) (small-medium-large resolution).

```
    <div class="grid-linear gap-10">
        <div class="box 33-50-100">


                <div class="grid-vertical">

                    <div class="box 50-50-100"> ...  </div>
                    <div class="box 50-50-100"> ...  </div>
                    <div class="box 50-50-100"> ...  </div>

                </div>

        </div>

        ...otherbox...

    </div>
```

***

### .TEXT
> Create a period or text group. all sub-elements will follow text formatting.
> image-cropping : cage of autocrop.
> crop-probe : dynamically captures the size of the crop at the resize.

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

***

### TABS-
> dynamic tabbed elements.
> tabs-linear: create a linear tabs;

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

> tabs-vertical: create a vertical tabs;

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
> dynamic clickable div.

```
   <div class="card">

        <div style="height:300px;">
            <img class="autocrop" alt="" src="backgroundurl.jpg" alt="" />
        </div>

        <span class="position-center align-center">
            <img src="iconurl.svg" height="80" width="80" alt="" />
        </span>

        <a class="hide" target="_top" href="linkurl"> go to product? </a>

    </div>
```

***

### ANCHOR, TARGET="_TOP" & .PEACK
> all anchor scrolls are animated automatically-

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
> Create a linear wide top menu asset.

```
    <nav class="wide">

        <ul style="float:left">

            <li>
                <a href="...">LOGO</a>
            </li>

        </ul>

        <ul style="float:right">

            <li>
                <a href="...">HOME</a>
            </li>

            <li class="fx-hover-fade">

                <p>HOVER ME!</p>

                <span class="box-fx">

                    <div> 
                         ...
                    </div> 

                </span>

            </li>

            <li class="fx-click-fade" data-sets="boxblock">

                <p>CLICK ME!</p>

                <div class="box-fx">

                    <div> 
                         ...
                    </div> 

                </div>

            </li>
        </ul>

        ...


        <div class="clear-fix"></div>

    </nav>
```

### NAV.SIDE-
> Create a linear wide top menu asset.

```
    <nav class="side-left"> (or side-right)
        <ul>
            
            ....

            <li class="fx-hover-fade">

                <p>HOVER</p>

                <span class="box-fx">

                    <div> 
                         ...
                    </div> 

                </span>

            </li>

            <li class="fx-click-fade">

                <p>CLICK</p>

                <div class="box-fx">

                    <div> 
                        ...
                    </div> 

                </div>

            </li>

            ....

        </ul>

    </nav>
```

***
### FX-
> Create a custom fx on a dv or dynamic asset.
> the standard fx of kimera is "fade".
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
> All type of Ui.

```

    DIV, SPAN, ELEMENTS

        <div class="button"> ... </div>
        <span class="button"> ... </span>
        <p class="button"> ... </p>


    LINK BUTTON

        <a class="button"> ... </a>

    LABEL (automatized)

        <label> ... </label>

    INPUT (automatized)

        <input type="text" value="..." />
        <input type="submit" value="..." />
        <input type="reset" value="..." />

    BUTTON (automatized)

        <button> ... </button>


    BUTTON NUMBER:

        <span class="button-number">
            <a>-</a>
            <p>0</p>
            <input type="text" value="0" readonly />
            <input type="number" min="-5" max="5" readonly />
            <a>+</a>
        </span>


    BUTTON DATE:

        <span class="button-date fx-click-fade">
            <p>Select a date</p>
            <input type="text" value="Select a date" />
        </span>


    BUTTON RANGE:

        <span class="button-range">
            <input type="range" class="range_slider" name="rangeInput" min="-100" max="100" value="0" />
            <input class="range_value" name="amount" />
        </span>


    BUTTON FILE:

        <span class="button-file">
            <input type="file" />
            <p data-sets="ellipsis">Upload File</p>
        </span>


    BUTTON SELECT:

        <span class="button-select fx-click-fade"> 
            <p>select an option...</p>
            <input type="text" value="select an option..." readonly nowrap /> 
            <div style="background: white; padding:10px;">
                <ul> 
                    <li> SELECTED-AAA </li> 
                    <li> SELECTED-BBB </li> 
                    <li> SELECTED-CCC </li> 
                    <li> SELECTED-DDD </li> 
                </ul>
            </div>
        </span>



    BUTTON OPTION (= select, change this for create a custom dropdown):

        <span class="button-option fx-click-fade"> 
            <p>option list...</p>
            <input type="text" value="option list..." readonly nowrap /> 
            <div style="background: white; padding:10px;">
                <ul> 
                    <li> OPTION 1 </li> 
                    <li> OPTION 2 </li> 
                    <li> OPTION 3 </li> 
                    <li> OPTION 4 </li> 
                </ul>
            </div>
        </span>


    TEXTAREA:

        <textarea> ... </textarea>


    CHECKBOX & RADIO "boxed":

        <span class="button-checkbox">
            <input type="checkbox" name="NAME_OF_CHECK" />
            <div><!--dot--></div>
        </span>

        <span class="button-radio">
            <input type="radio"" name="NAME_OF_RADIO" />
            <div><!--dot--></div>
        </span>


   //remember: div is wide button, span is partial button.
```

### BUTTON-GROUP
> group of Ui buttons.

```
    BUTTON GROUP

       <span class="button-group">

            <label>Color:</label>

            <span class="button-select fx-click-fade"> 

                <p>what's your preferite color?</p>

                <input value="what's your preferite color?" type="text"  readonly nowrap />

                <div class="space-10" style="backgroud:#fff;">
                    <ul> 
                        <li>Blue</li> 
                        <li>Red</li> 
                        <li>Yellow</li> 
                        <li>Green</li> 
                    </ul>
                </div>

            </span>

            <label>buy more! mooore!</label>

            <span class="button-number">
                <a>-</a>
                <p>00</p>
                <input type="text" value="" readonly />
                <input type="number" min="-100" max="100" readonly />
                <a>+</a>
            </span>

            <input type="submit" value="SAVE" />

        </span>

        <span class="button-group">

            <label><img src="./user.svg" alt="user name:"/></label>

            <input type="text" value="Username" />

            <label><img src="./password.svg" alt="password:"/></label>

            <input type="text" value="password" />

            <input type="submit" value="SIGN-IN" />

        </span>


   //remember: div is wide button, span is partial button.
```

### .CLEARIZED .NOBRODER .NOBKG
> Little Mod Ui asset for clear design.
> Exemple type: 

```
    <label class="button clearized"> 

        this label not have a clear design

    </label>


    <label class="button noborder"> 

        this label not have a border

    </label>


    <label class="button nobkg"> 

        this label not have a background

    </label>
```

