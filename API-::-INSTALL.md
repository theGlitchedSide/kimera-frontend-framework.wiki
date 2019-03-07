***

&nbsp;

![](https://raw.githubusercontent.com/ShapeGroup/kimera-frontend-framework/master/depot/smallban.install.jpg)

&nbsp;

# API - HOW INSTALL \ BASIC SETTINGS
**Where to find the files and how to set the head of the document.**



&nbsp;

___

&nbsp;

## FILE DEPLOYED
You can easily retrieve the files needed to run the framework through these three systems

&nbsp;

░░ **Core system files** <br />

__WARNING! WE ARE MODIFYING THE VERSION SYSTEM FOR THE FUTURE UPDATES__

__NO LINK, OLD OR NEW, IS CURRENTLY AVAILABLE AND VALID__

__WAITING SOMETHING NOW__


Local file installation:<br />
<table>
<tr>
<td>
 <a target:"_blank" href="https://github.com/ShapeGroup/kimera-frontend-framework/tree/master/deployed/%5B2.5.1-12%5D/row-pack">[Deployed row files]
</a>
</td>
<td>
 <a target:"_blank" href="https://github.com/ShapeGroup/kimera-frontend-framework/raw/master/deployed/%5B2.5.1-12%5D/dev-pack/k-core.zip">[Deployed dev pack]</a></td>
</tr>
</table>

Via rawcdn:<br />

| &nbsp; |    from        | css        | js         | flow |
|----------- |----------- |----------- |----------- |:-----------:|  
| backward-compatible url ||||
| &nbsp; | Github | [⍫ core.row.css](https://raw.githubusercontent.com/ShapeGroup/kimera-frontend-framework/master/deployed/%5B2.5.1-12%5D/row-pack/core.row.css) | [⍫ core.row.js](https://raw.githubusercontent.com/ShapeGroup/kimera-frontend-framework/master/deployed/%5B2.5.1-12%5D/row-pack/core.row.js)  | for downlaod only* |
| &nbsp; | GitCdn| [⍫ core.row.css](https://raw.githubusercontent.com/ShapeGroup/kimera-frontend-framework/master/deployed/%5B2.5.1-12%5D/row-pack/core.row.css) | [⍫ core.row.js](https://raw.githubusercontent.com/ShapeGroup/kimera-frontend-framework/master/deployed/%5B2.5.1-12%5D/row-pack/core.row.js)  | across versioning* |
| auto update url | &nbsp; | &nbsp; | &nbsp; | &nbsp; |
| &nbsp; |Githack|[⍫ core.row.css](https://rawcdn.githack.com/ShapeGroup/kimera-frontend-framework/d70ae10726214b50ad96e7234fbf1bde45aaf46e/deployed/latest-min-raw/core-cdnrow.css)|[⍫ core.row.js](https://rawcdn.githack.com/ShapeGroup/kimera-frontend-framework/d70ae10726214b50ad96e7234fbf1bde45aaf46e/deployed/latest-min-raw/core-cdnrow.js)|![](https://placehold.it/15/4ce291/000000?text=+)`autoupdate`|
| &nbsp; |Staticaly| [⍫ core.row.css](https://cdn.staticaly.com/gh/ShapeGroup/kimera-frontend-framework/master/deployed/latest-min-raw/core-cdnrow.css) | [⍫ core.row.js](https://cdn.staticaly.com/gh/ShapeGroup/kimera-frontend-framework/master/deployed/latest-min-raw/core-cdnrow.js)|![](https://placehold.it/15/4ce291/000000?text=+)`autoupdate`|

` *note: the github row is useful for reading.`<br />
`do not include the link in your releases (it will work). `

<br />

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
<a target:"_blank" href="https://github.com/ShapeGroup/kimera-frontend-framework/tree/master/blueprint/themes/velvet%20theme">[Velvet - Basic Theme Test]</a>
</td>
<td>
<a target:"_blank" href="https://github.com/ShapeGroup/kimera-frontend-framework/tree/master/blueprint/themes">[ All themes deployed ]</a>
</td>
</tr>
</table>

<br/>

░░ **layout blueprint download**

<table>
<tr>
<td>web pack comingsoon</td>
<td>app pack comingsoon</td>
<td>desk pack comingsoon</td>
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
  <meta name="viewport" content="width=device-width, height=device-height, initial-scale=1, user-scalable=no, minimal-   ui">
  <meta http-equiv="content-type" content="text/html; charset=utf-8">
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
  <link rel="stylesheet" href="./k-core/core.row.css"> <!-- or cdn -->
  <script type="text/javascript" src="./k-core/core.row.js"></script> <!-- or cdn -->

</head>
```
> Tips: _if you use worpress use get_parent_theme_file_path()."mypath"_


<br/><br/>
░░ **via html standard using less js for theme** (not raccomended*)

```
<head>

  <link rel="stylesheet/less" href="./k-theme/theme.less">
  <script src="https://cdnjs.cloudflare.com/ajax/libs/less.js/3.9.0/less.row.js"></script>

  <link rel="stylesheet" href="./k-core/core.row.css">
  <script type="text/javascript" src="./k-core/core.row.js"></script>

</head>
```
> *note: _the client-side version determines a probable flicker and delay of the framework loader. Using such client-side resources is highly discouraged!_


<br/><br/>
░░ **via nodejs and less npm** - [[less official doc](http://lesscss.org/)]

install k pack via npm (coming soon !)

```
<head>

  <link rel="stylesheet" href="./k-theme/theme.css">
  <link rel="stylesheet" href="./k-core/core.row.css">
  <script type="text/javascript" src="./k-core/core.row.js"></script>

</head>

```
> Tips-commandline: _npm install -g less_<br />
> Tips-commandline: _lessc ./www/k-theme/theme.less ./www/k-theme/theme.css_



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