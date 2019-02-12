***

&nbsp;

![](https://raw.githubusercontent.com/ShapeGroup/kimera-frontend-framework/master/storage/smallban.ui.jpg)

&nbsp;

# API - ALL BUTTON & UI ASSETS

**(ctrl/⌘+F and find)** // **Find here the fastest help on the class you have doubts about.**


![](https://placehold.it/15/daa235/000000?text=+) `/!\ some links do not work because we are updating these pages, be patient...`<br/>
![](https://placehold.it/15/7f3fe7/000000?text=+) `/!\ The ui could be subjected to a strong update in the next version...`


&nbsp;

___

&nbsp;



### ░░ PREMISE

In this section we can mean "ui" the stylized buttons and everything that goes around it. The native theme manages these elements with two classes: "button-action" (or even simply button) and "button-text".
In practice the clickable version or via the keyboard.

The extension of button-EXTENSION determines special structures that make the cross-browser UI, more usable, and certainly more interesting for the user. Most of these structures are just [pre-generated native framework outboxes](https://github.com/ShapeGroup/kimera-frontend-framework/wiki/API-::-CLASSES#--outbox-type) and editable by theme.

__NOTE: improvements and updates are already foreseen for this part of the framework__

for all the ui and in most cases the framework returns the value chosen by the user on different formats: text value, value, p text.

The following is the list of available button elements...

&nbsp;
___

&nbsp;

### ░░ generic .button \ .button-action

```

   <a class="button">link button</a>

   <button class="button">classic button</button>

   <input class="button" type="submit" value="SUBMIT" />

   <input class="button" type="reset" value="RESET" />

```

### ░░ all .button-text

```

   <input class="button-text" type="text" placeholder="your text" />

   <input class="button-text" type="email" placeholder="your@email.com" />

   <input class="button-text" type="search" placeholder="search now" />

   <input class="button-text" type="url" placeholder="www.yoursite.com" />

   <input class="button-text" type="tel" placeholder="+39 000 00 00 0000" pattern="[0-9]{10}" />

   <textarea class="button-text">Exemple...</textarea>

```


### ░░ .button-file

```

   <div class="button-file">
      <input type="file" />
      <p class="ellipsis">Upload File</p>
   </div>

```

### ░░ .button-select

At the click automatically generates an outbox (to be stylized via theme) for the selection of elements.

```

   <div class="button-select">
      <select value="select an option...">
         <optgroup label="type of coding">
               <option value="CSS">CSS</option>
               <option value="JAVSCRIPT">JAVSCRIPT</option>
               <option value="HTML">HTML</option>
               <option value="PHP">PHP</option>
         </optgroup>

         ...
      </select>
   </div>

```

### ░░ .button-date

At the click automatically generates an outbox datepicker (to be stylized via theme) for the selection of date.

```

   <div class="button-date">
      <p>Select new date...</p>
      <input type="text" value="Select a date" />
   </div>

   // note: date for now is only UTC

```

### ░░ .button-time (next version)

```

   <input class="button-time" type="time" placeholder="select a time">

```

### ░░ .button-number

returns numbers from - infinity, -1, 0, 1, 10 to + infinity

```

   <div class="button-number">
      <a> - </a> // an icon is more recommended ...
      <p>0</p>
      <input type="number" min="-10" max="+10" value="0" readonly />
      <a> + /a>
   </div>

```

### ░░ .button-range

It can be single or multi-range (as in the example).
When it is multirange the values ​​can not overlap.

```

   <div class="button-range">
      <div class="group">
         <span class="bullet"><p>0</p></span>
         <input class="slider" type="range" value="-100" min="1" max="200" />
         <input class="slider" type="range" value="100" min="1" max="200" />
         <input class="slider" type="range" value="200" min="1" max="200" />
      </div>

      <div class="monitor">
         <span>min</span>
         <span>max</span>
      </div>

   </div>

   // Note: Not raccomended. Not good compatibility (Updates are in progress)

```


### ░░ .icon-

icon tries to position any image in the correct way on a button

```

   <button class="button-action">
      <img class="icon-before" src="data:image/svg+xml;utf8;base64, --- " />
      <img class="icon" src="data:image/svg+xml;utf8;base64, --- " />
      <img class="icon-after" src="data:image/svg+xml;utf8;base64, --- " />
   </button>

```


### ░░ .button-checkbox

```

   <div class="button-checkbox">
      <p class="before">mini label &nbsp;&nbsp;</p>
      <input type="checkbox" name="checkbox" />
      <span></span>
      <p class="after"> &nbsp;&nbsp; mini label</p>
   </div>

   note: before & after can be used on each button

```

### ░░ .button-radio

```

   <div class="button-radio">
      <p class="before">mini label &nbsp;&nbsp;</p>
      <input type="radio" name="radio" />
      <span></span>
      <p class="after"> &nbsp;&nbsp; mini label</p>
   </div>

   note: before & after can be used on each button

```

### ░░ Label Text

```

   <label class="button-text">
      Label
   </label>

```

### ░░ button-group \ set-mobile
Method to group the buttons.
set-mobile makes monolith the first linear construct.

```

  <div class="button-group">
     //all button
     //linear - overflow ellipsed
  </div>

  <div class="button-group setmobile">
     //all button
     //under 920px is monolithic
  </div>

  note: in div is block (wide) group
  note: in span is inline (partial) group
  note: setmobile is always wide (not raccomended)

```

### ░░ all reset classes

In many cases it may be necessary to build a particular button while relying on existing ones. If you do not want to set everything from zero, if you need, you can use a series of "resetter" to clear some graphic values ​​from the theme.

```

   .clearized .nobkg .noborder .noshadow .noradius

   exemple:

   <button class="button nobkg">
      <div class="absolute-center animatedcssbackground"></div>
      button custom
   </button>

```


&nbsp;

***

&nbsp;

## Step by step from start<br />
Install the files and set up the document. The topic: [[from start to...]](https://github.com/ShapeGroup/kimera-frontend-framework/wiki/API-::-INSTALL)

## Framework Classes<br />
List and use of all class of the framework. The topic: [[API - Classes]](https://github.com/ShapeGroup/kimera-frontend-framework/wiki/API-::-CLASSES) 

## How to create a theme<br />
Guideline for make a good theme in kimera framework. The topic: [[GL - Theme]](https://github.com/ShapeGroup/kimera-frontend-framework/wiki/GL-::-THEME) 