***

&nbsp;

![](https://raw.githubusercontent.com/ShapeGroup/kimera-frontend-framework/master/storage/smallban.ui.jpg)

&nbsp;

# API - ALL BUTTON & UI ASSETS

**(ctrl/⌘+F and find)** // **Find here the fastest help on the class you have doubts about.**


![](https://placehold.it/15/daa235/000000?text=+) `/!\ some links do not work because we are updating these pages, be patient...`<br/>
![](https://placehold.it/15/cb581f/000000?text=+) `/!\ attention - this page has not been completed yet!`<br/>
![](https://placehold.it/15/7f3fe7/000000?text=+) `/!\ The ui could be subjected to a strong update in the next version...`


&nbsp;

___

&nbsp;



### ░░ .COMING SOON... A FEW DAYS...

&nbsp;

___

&nbsp;

### ░░ Generic .button \ .button-action

```

   <a class="button">link button</a>

   <button class="button">classic button</button>

   <input class="button" type="submit" value="SUBMIT" />

   <input class="button" type="reset" value="RESET" />

```

### ░░ .button-file

```

   <div class="button-file">
      <input type="file" />
      <p class="ellipsis">Upload File</p>
   </div>

```

### ░░ .button-select

```

   <select class="button-select" value="select an option...">
      <optgroup label="type of coding">
            <option value="CSS">CSS</option>
            <option value="JAVSCRIPT">JAVSCRIPT</option>
            <option value="HTML">HTML</option>
            <option value="PHP">PHP</option>
      </optgroup>

      ...
   </select>

```

### ░░ .button-date

```

   <div class="button-date">
      <p>Select new date...</p>
      <input type="text" value="Select a date" />
   </div>

```



### ░░ .button-time (next version)

```

   <input class="button-time" type="time" placeholder="select a time">

```

### ░░ .button-number

```

   <div class="button-number">
      <a> - </a>
      <p>0</p>
      <input type="number" min="-5" max="5" value="0" readonly />
      <a> + /a>
   </div>

```

### ░░ .button-range

```

   <div class="button-range">
      <div class="group">
         <span class="bullet"><p>0</p></span>
         <input class="slider" type="range" value="20" min="1" max="200" />
         <input class="slider" type="range" value="100" min="1" max="200" />
         <input class="slider" type="range" value="190" min="1" max="200" />
      </div>

      <div class="monitor">
         <span>min</span>
         <span>max</span>
      </div>

   </div>

```


### ░░ .icon-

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

```

### ░░ .button-radio

```

   <div class="button-radio">
      <p class="before">mini label &nbsp;&nbsp;</p>
      <input type="radio" name="radio" />
      <span></span>
      <p class="after"> &nbsp;&nbsp; mini label</p>
   </div>

```

### ░░ Label Text

```

   <label class="button-text">
      Label
   </label>

```



### ░░ Label Text

```

   <label class="button-text">
      Label
   </label>

```

### ░░ button-group \ go-mobile

```

  <div class="button-group">
     ....
  </div>

  <div class="button-group go-mobile">
     ....
  </div>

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


### ░░ all reset classes

```

   .clearized .nobkg .noborder .noshadow .noradius

   exemple:

   <div class="smallradius">
      <button class="button nobkg">
         <div class="absolute-center animatedcssclass"></div>
            button custom
      </button>
   </div>

```