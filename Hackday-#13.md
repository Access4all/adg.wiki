## Participants:
* Josh Muheim (Access4All)
* Esther Brunner (Zeix), 
* Donato Rotunno (Liip)
* Nicolas Ricklin (Liip)
* Thomas Jaggi (früher Unic),
* Jürgen Rudigier (Hinderling Volkart)
* Luc Guillemot (Interactive Things)
* Graciela Schütz (Unic)


## WCAG 2.1 (new Version)
Josh presents the new WCAG 2.1, retrospecting the 1.0. and 2.0 (the later is still current).

* Released June 2018
* Backwards compatible (new additions to the 2.0)
* Speech recognition (like Siri, Alexa)
* 1 new guideline 
* 17 new success criteria (A: 5, AA: 7, AAA: 5)

Josh presents a visual map of the new WCAG 2.1 by Intopia, [WACAG 2.1 Visual Map by Intopia](https://intopia.digital/articles/intopia-launches-wcag-2-1-map/)

New additions:

### Orientation (AA)
Content needs to adapt to the content (landscape or portrait).
A4All evaluates this with the browser developer tools to simulate mobile devices.

### Identify Input Purpose (AA)
Form fields need proper autocomplete attribute, there are 53 input purposes as possible values found here [WCAG 2.1 Input Purposes](https://www.w3.org/TR/WCAG21/#input-purposes)
A4All evaluates this by inspecting with e.g. manual code inspection, Chrome auto-fill (or similar), Web developer toolbar (displaying form details), or automatically by script (new idea).

### Reflow (AA)
Content must adapt to the viewport (reflow), no need to scroll in two dimensions in the same container and content isn't overlapped. Exceptions are images, maps, diagrams video, games and data tables.
A4All evaluates this with the browser developer tools to simulate mobile devices, and inspects visually if there are overlapped content.

### Non-Text Contrast (AA)
Contrasts of non-text-context must be 3:1 e.g. (field-input frame-lines, frame-lines, graphical objects, icons)
Objects don't necessarily need a border,, as long as the are perceivable as intended (e.g. buttons is perceived as a button).
Hover states doesn't need to have any additional contras requirements.

### Text Dimensions (AA)
Text dimensions need to be adaptable to at least without clipping or horizontal scrolling, no overlapping texts (exceptions e.g. video subtitles, pdf's).

### Content on Hover or Focus (AA)
Content that appears as the result of a hover or keyboard needs to be controllable by the user.
(not overlapping with other contents, no clipping, and they must be dismissible).
Evaluation by manual inspection.

### Character Key Shortcuts (A)
Single character key shortcuts must be configurable to remap them or to be turned off. Due to voice-recoginition or to screen-readers softwares.

### Pointer Gestures (A)
For complex gestures provide simple alternates to interact with content, most relevant for mobile apps.
Evaluation by manual inspection.



