---

[![](https://img.shields.io/badge/_⚠_WARNING_!!_-orange.svg)]()

<b>THIS REPOSITORY WILL BE UPDATED TO VERSION 2.8.X IN DAYS...
PLEASE LEAVE THE MAXIMUM CONTENT POSSIBLE ON YOUR SITES AND DO NOT USE CDNs.
THANK YOU </b>

[![](https://img.shields.io/badge/_⚠_IMPORTANT!!_-gray.svg)]()

Kimera CSS is approaching its peak. Over the next 4 months we will build the last parts and prepare the work for major changes and new projects combined. These steps towards the future will necessarily involve: change of name, development agency, and obsolescence of all the static urls currently in use.

It will be a profound transformation.
we invite everyone to download and update the packs used to avoid finding themselves with no references on their sites and apps. In summary "**don't rely on cdn! They will probably be lost**"

thank you all.

---

If you like this project, you would like to click on the ★ above the [github page](https://github.com/ShapeGroup/kimera-frontend-framework) and follow us on the official fanpage: [kimera framework](https://www.facebook.com/KimeraFramework)

---

&nbsp;

![](https://raw.githubusercontent.com/ShapeGroup/kimera-frontend-framework/master/depot/smallban.theme.jpg)

&nbsp;

---

&nbsp;

# GUIDELINE - CREATE & MOD A THEME

**Create a custom theme for app, web and software.**

&nbsp;

---

&nbsp;

## CORE CSS Vs THEME COMPILED


Unlike other frameworks, this divides what is necessary and immutable from everything that is a stylistic issue. The task of the Core is precisely that of "setting each element in the correct way", that of the Theme is "making it user friendly ... beautiful".

This answers one of the oldest questions on the framework: "why the core is in css and the theme is in less?"

The Core system is pure css because it is compatible with every type of compiler present today. It is obvious that Less is not a mandatory tool. You can, in fact, choose any compiler, but less is recommended and helps a lot.

Once loaded the k-core folder (or however included via cdn) it is the turn of the theme. Then copy the k-theme folder inside your root.

`/k-theme/theme.css -> It's the basic file of theme.`

we suggest to create a "**app.css**" ,"**web.css**,**desk.cc**" for the software for all types of custimez details.

&nbsp;
___
&nbsp;

## INTO THE THEME LOGIC
&nbsp;

> We state that the stylist could be modified and structured in a thousand different ways (it depends on you) but, to maintain maximum compatibility, it is advisable to maintain a scheme like the one provided in the demo provided.

> To this end, we advise you to think in terms of "_params and properties of the theme_", ie recyclable nomenclature between a site and another (or app or software)

&nbsp;

░░ **Sections Orders** <br />

the stylist is divided into three parts:
- the first manages the variables of the theme such as color, spaces, basefonts and fonts. (**_paramas_**)
- the seconds manages all paramenter of theme applied to template (**_property_**)
- the third one manages all the style of each component supplied through the core of the framework (for example the buttons or the datepicker, the tables or the menus ...)

Distinguishing them is very simple thanks to the simple headcode like this:

```

//////////////////////////////////////////////////////////////////////////////////
////////////////////////////////////////////////////////////////// Params of theme
//////////////////////////////////////////////////////////////////////////////////

---- common vars of this theme

//////////////////////////////////////////////////////////////////////////////////
////////////////////////////////////////////////////////////// Properties of theme
//////////////////////////////////////////////////////////////////////////////////

---- all property of this theme

//////////////////////////////////////////////////////////////////////////////////
////////////////////////////////////////////////////////// Assets, Components, Gui
//////////////////////////////////////////////////////////////////////////////////

.... all from core

```

&nbsp;

░░ **Sections One - Colors scheme & Vars** <br />

The first thing we find in this section is the color scheme.

The theme manages the colors as if they were the result of the photoshop curves with a series of variables that represent the dark parts, the light ones and finally ... the color (probably will be taken from the brand)

The colors are also divided by line ... so that you have a clear logic on their use. To understand this, just look at this scheme:

![color-scheme](https://raw.githubusercontent.com/ShapeGroup/kimera-frontend-framework/master/depot/colorscheme.jpg)

Which we find identical then in the code;

```

// Low tone         | midtone             | cleartone           
@tone1:   #2d2d2d;    @tone2:   #424242;    @tone3:   #555555;
@tone4:   #e8e8e8;    @tone5:   #ededed;    @tone6:   #ffffff;
@color1:  #9188ae;    @color2:  #B29BFF;    @color3:  #cbbbff;


@status1: #1dc4d5; // pass
@status2: #96e93b; // news
@status3: #eed215; // alarm
@status4: #b12b2b; // error

```


Next we find a _basic space_ that is used for the proportions (it will be multiplied, added, subtracted and divided later among the other sections) and then the material that is needed for the texts ie: "_font, basefont size, font allocation_":


```

   //import font (not raccomended)
   @import url('...'); 

   //common elements space
   @basespace: 12px;

   //common text vars
   @basefont: 0.75rem;
   @baseline: 18px;

   @title: 'fontname', sans-serif;
   @text: 'fontname', sans-serif;
   @code: 'fontname', sans-serif;

   //common radius and other...
   @radius: 	5px;

```

finally we will find all the particularities related to the radius, opacity, shadows, the filters etc. 

&nbsp;

░░ **Sections Two - common properties** <br />

In this section we find the "properties" that use the parameters of the previous section.
By the term "properties" we mean those standard elements that can combine to create new patterns on HTML.
ex: "bkg-tone-1 font-size-7-color-3"

they are a background property, a text size property, a text color property that can be applied and combined anywhere.

The first of the properties is that of the text (color and size) where you define how and how much the font is _elastic based*_ on a simple proportion. Here is an example:


*note: The basefont is targeted on size 8, that of the standard text.
Micro wording and sub / sup are expressed by the small size-9, the "big font" by 7. All others are considered titles. Lately we are experiencing difficulties in the use of elastic fonts - in fact, we are thinking of rebuilding or removing this in future versions - however: Note that "the bigger the font, the more it will be subject to the proportion between basefont size and viewport size" therefore a dimension-1 is more subject to shrinkage than dimension-4 etc.


```

   [class*=font-][class*=-dark-1]
   {
      color: @dark1;
   }

   body,
   [class*=font-][class*=-size-8]
   {
      font-size: calc( @basefont + (2)  * ((100vw + 100px)/(1000)));
   } 

   [class*=font][class*=-expanded]
   {
      letter-spacing: 5px;
   }

```

Finally we find all the other parameters for stylization, such as background and border or filter ...

```

   .bkg-dark-1 { background-color: @dark1; }
   [class*="border-1"]{border-color: @dark-fade; }
   [class*="radius-medium"]{ border-radius: @radius/1.5; -webkit-border-radius: @radius; }
   other...

```

All these elements can be applied to any html construct. If left with the same names will automatically (obviously) be compatible between one construct and another.

Same thing happens for the next section.

&nbsp;

░░ **Sections three - Assets, Components, Gui** <br />

In this last part of the theme we find all sorts of Ui present in the framework. From the loader to the tables, from the buttons to their derivatives and beyond.

Here you have to set the desired formatting for each element of the core system (and then if you invent it).

&nbsp;

## Share and download themes<br />

You can download any theme that is given to us by the appropriate section.

If you want to collaborate or send us your theme you can contact us through the fanpage.

&nbsp;

[ [Theme download list](https://github.com/ShapeGroup/kimera-frontend-framework/tree/master/blueprint/themes) ]

&nbsp;

***

&nbsp;

## Step by step from start<br />
Install the files and set up the document. The topic: [[from start to...]](https://github.com/ShapeGroup/kimera-frontend-framework/wiki/API-::-INSTALL)

## Framework Classes<br />
List and use of all class of the framework. The topic: [[API - Classes]](https://github.com/ShapeGroup/kimera-frontend-framework/wiki/API-::-CLASSES) 


## Framework Ui<br />
List and use of all Ui of the framework. The topic: [[API - Ui]](https://github.com/ShapeGroup/kimera-frontend-framework/wiki/API-::-UI-ASSET) 



## The Effector<br />
Css effects and kimera framework. The topic: [[API- EFFECTOR]](https://github.com/ShapeGroup/kimera-frontend-framework/wiki/API-::-EFFECTOR) 

