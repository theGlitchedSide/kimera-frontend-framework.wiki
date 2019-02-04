***

&nbsp;

![](https://raw.githubusercontent.com/ShapeGroup/kimera-frontend-framework/master/storage/smallban.install.jpg)

&nbsp;

# API - HOW INSTALL \ BASIC SETTINGS

![](https://placehold.it/15/daa235/000000?text=+) `/!\ some links do not work because we are updating these pages, be patient...`<br/>
![](https://placehold.it/15/cb581f/000000?text=+) `/!\ attention - this page has not been completed yet!`

&nbsp;

___

&nbsp;

## FILE DEPLOYED
You can easily retrieve the files needed to run the framework through these three systems

&nbsp;

░░ **Core system files** <br />

Local file installation:<br />
<table>
<tr>
<td>
 <a target:"_blank" href="https://github.com/ShapeGroup/kimera-frontend-framework/tree/master/deployed/latest%20min%20pack">[⍌ Deployed min pack]
</a>
</td>
<td>
 <a target:"_blank" href="https://github.com/ShapeGroup/kimera-frontend-framework/tree/master/deployed/latest%20dev%20pack">[⍌ Deployed dev pack]</a></td>
</tr>
</table>

Via rawcdn:<br />

|            | css        | js         |
|----------- |----------- |----------- |
| Github | [⍫ gitraw - core.min.css](https://raw.githubusercontent.com/ShapeGroup/kimera-frontend-framework/master/deployed/latest%20min%20gitraw/core.min.css) | [⍫ gitraw - core.min.js](https://raw.githubusercontent.com/ShapeGroup/kimera-frontend-framework/master/deployed/latest%20min%20gitraw/core.min.js)  |
|GitCdn|[⍫ gitcdn - core.min.css](https://gitcdn.xyz/repo/ShapeGroup/kimera-frontend-framework/master/deployed/latest%20min%20gitraw/core.min.css) | [⍫ gitcdn - core.min.js](https://gitcdn.xyz/repo/ShapeGroup/kimera-frontend-framework/master/deployed/latest%20min%20gitraw/core.min.js) |
|Githack|[⍫ cdnhack - core.min.css](https://rawcdn.githack.com/ShapeGroup/kimera-frontend-framework/00a84a2f8410e27490fd1542573e18fe031475e5/deployed/latest%20min%20gitraw/core.min.css)|[⍫ cdnhack - core.min.js](https://rawcdn.githack.com/ShapeGroup/kimera-frontend-framework/00a84a2f8410e27490fd1542573e18fe031475e5/deployed/latest%20min%20gitraw/core.min.js)|
|Staticaly| [⍫ cdnsta - core.min.css](https://cdn.staticaly.com/gh/ShapeGroup/kimera-frontend-framework/master/deployed/latest%20min%20gitraw/core.min.css)|[⍫ cdnsta - core.min.js](https://cdn.staticaly.com/gh/ShapeGroup/kimera-frontend-framework/master/deployed/latest%20min%20gitraw/core.min.js)|

Install via NPM Package:<br />
<table>
<tr>
<td>
[ ⍢ under costruction comingsoon...]
</td>
</tr>
</table>

<br/>

░░ **basic theme download** <br />
<table>
<tr>
<td>
[ ⍌ Deployed theme pack comingsoon...  ]
</tr/>
</td>
</table>

<br/>

░░ **layout blueprint download**

<table>
<tr>
<td> ⍌ web pack comingsoon...   </td>
<td>  ⍌ app pack comingsoon... </td>
<td> ⍌ desk pack comingsoon... </td>
</tr>
</table>


&nbsp;

Once you have the files, you will need 3 steps:

A) creates a web based document (html or php) and sets the head as per passage: [LINK](https://github.com/ShapeGroup/kimera-frontend-framework/wiki/API-::-INSTALL#head-of-document)

B) in the body sets a viewport according to your needs. More information here: [LINK](https://github.com/ShapeGroup/kimera-frontend-framework/wiki/API-::-VIEWPORTS)

C) The framework is useful but, without a theme, it is not understandable ... create or download a theme following the guidelines: [LINK](https://github.com/ShapeGroup/kimera-frontend-framework/wiki/GL-::-THEME)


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
░░ **via php using less php for theme** - [[ download less php ](http://leafo.net/lessphp/)]

```
<head>

  <?php
	$lesspath = "/yourlibspath/lessc.inc.php";
  	$inputFile =  "/k-theme/theme.less";
  	$outputFile =  "/k-theme/theme.css";
  	require_once $lesspath; $less = new lessc;
  	$less->compileFile($inputFile,$outputFile);
  ?>

  <link rel="stylesheet" href="./k-theme/theme.css">
  <link rel="stylesheet" href="./k-core/core.min.css"> <!-- or cdn -->
  <script type="text/javascript" src="./k-core/core.min.js"></script> <!-- or cdn -->

</head>
```
> Tips: _if you use worpress use get_parent_theme_file_path()."mypath"_


<br/><br/>
░░ **via html standard using less js for theme** (not raccomended*)

```
<head>

  <link rel="stylesheet/less" href="./k-theme/theme.less">
  <script src="https://cdnjs.cloudflare.com/ajax/libs/less.js/3.9.0/less.min.js"></script>

  <link rel="stylesheet" href="./k-core/core.min.css">
  <script type="text/javascript" src="./k-core/core.min.js"></script>

</head>
```
> *note: _the client-side version determines a probable flicker and delay of the framework loader. Using such client-side resources is highly discouraged!_


<br/><br/>
░░ **via nodejs and less npm** - [[less official doc](http://lesscss.org/)]

install k pack via npm (coming soon !)

```
<head>

  <link rel="stylesheet" href="./k-theme/theme.css">
  <link rel="stylesheet" href="./k-core/core.min.css">
  <script type="text/javascript" src="./k-core/core.min.js"></script>

</head>

```
> Tips-commandline: _npm install -g less_<br />
> Tips-commandline: _lessc ./www/k-theme/--theme.less ./www/k-theme/theme.css
_


<br/><br/>
░░ **via electron** Undertesting

```

<head>

  Coming soon!

</head>
```

&nbsp;

***

&nbsp;

## Next Step<br />
Once installed the framework and set the head you will need to apply a viewport correct to your needs. The topic: [[from head to viewports]](https://github.com/ShapeGroup/kimera-frontend-framework/wiki/API-::-VIEWPORTS)