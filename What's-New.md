[![](https://img.shields.io/badge/::::::WARNING!!::::::-orange.svg)]()
<br><b>THIS REPOSITORY WILL BE UPDATED TO VERSION 2.8.X IN DAYS...
PLEASE LEAVE THE MAXIMUM CONTENT POSSIBLE ON YOUR SITES AND DO NOT USE CDNs.
THANK YOU </b>

<hr>

If you like this project, you would like to click on the ★ above the github page and follow us on the official fanpage: kimera framework

<hr>

&nbsp;

## What's new in 2.8.X?

&nbsp;

First of all we have obviously solved the various drawbacks of the last version, beyond this, v 2.8.X is full of news!
Let's try to make a list of what represents a passage from 2.7 to 2.8 taken from the closure and release of the project:

&nbsp;
&nbsp;

---

### ADDONS / FEATURE:


**➜ Full file loader system**

A system with different styles for multiple file type reading before server upload.

- draggable order of loaded files
- read multi/single file, reset, update input
- different types and diplay layouts (single box (classic & custom icons), multiple "line, in grid, in wall (ending)"
- convert in b64 & web mime
- noweb => binary
- big file data (only binary)
- create previews || standard css bkg
- img (auto resize, different resolution output, previews )
- svg + preview
- icon + preview
- gif + preview
- video[1] + preview
- audio[1] + preview
- mex and fails on errors

Limit: It's unable to convert & compress; (only binary chunks);
Limit: retrive start data // is it possibile?  Currently NO.

&nbsp;

**➜ Fake dialog**

- custom confirm, prompt and alert via outbox design. On next can make a scriptable fake dialog inline of outbox panels style

Limit: It's not real js module

&nbsp;

**➜ Paginantion preset**

- Simple js paginator model

&nbsp;

**➜ Drag and drop system : Box Grabs**

- .grabslot-[thelayerofdraganddrop]
- .grabbox (is the main draggable wrap)
- return data result (object)

&nbsp;

**➜ Popover system**

- popovers (tooltips) in onhover (inline text)
- popovers (tooltips) onclick (or out of text)

&nbsp;

**➜ Video/Audio players system**

- Ui audio player kit
- Ui Video player kit
- automatic video by social (partially supported/experimental)

&nbsp;

**➜ Collapsable system**

  - details (update)
  - spoilers (new!)
  - three (new!)
  - tabs-x (updated)
  - tabs-y (updated)

&nbsp;

---

### Ui:

- optimized: all class of ui and relative resetter's.
- deprecated: -action & -text
- button, submit, reset, label, email, phone, site, search, number, text, textarea are now applicable without intermediaries
- new: button-timer (timer/countdown)
- new: button password with hide/show
- new: button rating
- button-number optimized
- button-checkbox/radio optimized
- button-range optimized
- button-date optimized
  - added drag on years & month, start date, range date, min max year
- button-select optimized + new: button-dropdown
  - add: hide/show items via search, multiple selections
  - now: &lt;option value = '1'&gt; mylabel &lt;/&gt; label will be displayed in the view,  the field saved the id;
- button-file (in progress...)
- button-time -> button-clock
    - new design + start time + check range
- [whatwg](https://wiki.whatwg.org/wiki/Presentational_elements_and_attributes) standard alignment 
- other little improvements ... 

Limit: 
>99% of framework passed w3c testers but HTML <span> Tag have conflict from 2021.
>In version 3.0 the framework will approach the custom tags and MVC patterns and the shortcomings for alignments to w3c.

---

**➜ All Core improvements**

