***

&nbsp;

![](https://i.imgur.com/FKX27cC.jpg)

&nbsp;

***
## SECTION UNDER COSTRUCTION....
***


&nbsp;

## FILE DEPLOYED
You can easily retrieve the files needed to run the framework through these three systems

&nbsp;

░░ **Core system files** <br />

Local file installation:<br />
[ [⍌ Deployed min pack](...) ][ [⍌ Deployed dev pack](...) ]

Via rawcdn:<br />
[ [⍫ gitraw - core.min.css](...) ][ [⍫ gitraw - core.min.js](...) ]<br />
[ [⍫ cdnraw - core.min.css](...) ][ [⍫ cdnraw - core.min.js](...) ]

Install via NPM Package:<br />
[ [⍢ under costruction ](try later...) ]

<br/>

░░ **basic theme download** <br />
[ [⍌ Deployed theme pack](...) ]

<br/>
░░ **layout blueprint download** <br />
[ [⍌ Deployed web pack](...) ][ [⍌ Deployed app pack](...) ][ [⍌ Deployed desk pack](...) ]


&nbsp;

***

&nbsp;

## HEAD OF DOCUMENT<br />
Knowing where to find the files is now to build a first basic layout by correctly setting up a document.<br />
Ps.In these examples we have used the pack locally, but it is obvious that you can also use cdn or other sources.

<br />

first we set the meta-viewport:
```
  <meta name="viewport" content="width=device-width, height=device-height, initial-scale=1, user-scalable=no, minimal-ui">
```

<br/><br/>
░░ **via php using less php for theme** - [[ download less php ]](leafo.net/lessphp/src/lessphp-0.4.0.tar.gz)

```
<head>

  <?php
	$lesspath = "/yourpath/lessc.inc.php";
  	$inputFile =  "/kimera/theme/theme.less";
  	$outputFile =  "/kimera/theme/theme.css";
  	require_once $lesspath; $less = new lessc;
  	$less->compileFile($inputFile,$outputFile);
  ?>

  <link rel="stylesheet" href="./kimera/theme/theme.css">
  <link rel="stylesheet" href="./kimera/core/core.min.css"> <!-- or cdn -->
  <script type="text/javascript" src="./kimera/core/core.min.js"></script> <!-- or cdn -->

</head>
```
> Tips: _if you use worpress use get_parent_theme_file_path()."mypath"_


<br/><br/>
░░ **via html standard using less js for theme** (not raccomended*)

```
<head>

  <link rel="stylesheet/less" href="./kimera/theme/theme.less">
  <script src="https://cdnjs.cloudflare.com/ajax/libs/less.js/3.9.0/less.min.js"></script>

  <link rel="stylesheet" href="./kimera/core/core.min.css">
  <script type="text/javascript" src="./kimera/core/core.min.js"></script>

</head>
```
> *note: _the client-side version determines a probable flicker and delay of the framework loader. Using such client-side resources is highly discouraged!_


<br/><br/>
░░ **via nodejs and less npm** - [[less official doc](http://lesscss.org/)]

```
<head>

  <link rel="stylesheet" href="./kimera/theme/theme.css">
  <link rel="stylesheet" href="./kimera/core/core.min.css">
  <script type="text/javascript" src="./kimera/core/core.min.js"></script>

</head>

```
> Tips-commandline: _npm install -g less_<br />
> Tips-commandline: _lessc ./www/kimera/theme/theme.less ./www/kimera/theme/theme.css_

or install k pack via npm (ops... coming soon on next version!)

<br/><br/>
░░ **via electron** Undertesting

```
<head>

  Coming soon!

</head>
```


&nbsp;

## BASIC VIEWS TYPE
the framework, in the current version, has 2 types of viewport and 2 types of layouts. However, soon, those for electron will be added.

Let's see the current elements together:


<br/>

░░ **WEB PAGE VIEW EXEMPLE**

<br />

```
<!DOCTYPE html>

<html lang="XX" xml:lang="XX" xmlns="http://www.w3.org/1999/xhtml" >

    <head>

      <title>K - WEB VIEWPORT</title>

      ....

    </head>

    <body>

        <div class="loader active">
            <span class="spinner-box">

                <div class="yourspinner">
                    // it is good practice to save your spinner in the theme folder
                    // remember to synchronize the color of the loader with that of the page
                </div>

            </span>
        </div>

        <div class="viewport-web scroll-y"> // or-x

            <a href="#mysection">A</a>
            <div name="mysection">
                // or... Your nav types, limiters, grids, contents...
            </div>

        </div>

        <div class="top>
           <a>top of page</a>
        </div>

        // other outbox and modal

    </body>

</html>
```

<br/>

░░ **CORDOVA APP VIEW EXEMPLE**

<br />

```
<!DOCTYPE html>

<html lang="XX" xml:lang="XX" xmlns="http://www.w3.org/1999/xhtml" >

    <head>

      <title>K - APP VIEWPORT</title>

      ....

    </head>

    <body>

        <div class="loader active">
            <span class="spinner-box">

                <div class="yourspinner">
                    // it's good practice to save your spinner in the theme folder
                    // remember to synchronize the color of the loader with that of the page
                </div>

            </span>
        </div>

        <div class="viewport-app">

            <div class="view-controller">

                <a class="prev-view">prev</a>

                <a class="pointer">A</a>
                <a class="pointer">B</a>
                <a class="pointer">C</a>

                <a class="next-view">next</a>

            </div>

            <div class="view-group">

               <div class="view active">page contents...</div>
               <div class="view">page contents...</div>
               <div class="view">page contents...</div>

            </div>

        </div>

        // other outbox and modal

        // other cordova libs & plugin

    <body>

</html>
```
<br/>

░░ **ELECTOR VIEW EXEMPLE** <br />

```
<head>

  Coming soon!

</head>
```
