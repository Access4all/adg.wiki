# Hackday 7, August 16, 2018

## Table of contents
* [General Information](#general-information)
  + [Participants](#participants)
  + [New team member](#new-team-member)
* [Review of Go-Live](#review-of-go-live)
* [Feedbacks to the guide](#feedbacks-to-the-guide)
* [New content](#new-content)
  + [Basics, Fundamentals](#basics--fundamentals)
  + [More formats](#more-formats)
  + [ARIA / complex JavaScript applications in general](#aria---complex-javascript-applications-in-general)
  + [Multimedia/Content](#multimedia-content)
  + [More bookmarklets](#more-bookmarklets)
  + [Mobile](#mobile)
  + [General information about content and structure](#general-information-about-content-and-structure)
* [Editorial process and quality assurance](#editorial-process-and-quality-assurance)
  + [Responsibilities, editorial process](#responsibilities--editorial-process)
  + [Process](#process)
* [“The alliance”, Spreading the Word, Fundraising](#-the-alliance---spreading-the-word--fundraising)
  + [What is the alliance?](#what-is-the-alliance-)
  + [Further development and impact](#further-development-and-impact)
* [Joshua’s absence](#joshua-s-absence)
* [Next steps](#next-steps)
  + [Topics](#topics)
    - [Meta-level](#meta-level)
    - [Content](#content)
      * [Communication/Marketing/Financing](#communication-marketing-financing)
  + [Next hackday](#next-hackday)

## General Information

First hack day after the go-live at Zeix in Zurich

### Participants
* Joshua Muheim: Initiator and main ADG contributor, full-stack dev, worked for “Access for All”. Has left the foundation, is now freelancer. Is here rather as a mediator and expert with a lot of background knowledge
* Markus Graf: studied psychology, works at the ZHAW as a full-stack dev 
* Thomas Jaggi, Unic: Frontend dev. Mainly responsible for the ADG build system
* Andreas Moesch, Nothing Interactive: Designer, new participant/contributor, interested personally and professionally in the topic
* René Stalder, Nothing Interactive: Frontend dev, back in a company after self-employment. Already contributed on Github, first hackday, interested in the topic of accessibility, also professionally a topic, many corresponding customers
* Bernhard Heinser: former managing director of the foundation. ADG promoter. Newly retiered, therefore also in a transition phase. Looks for opportunities to get involved. Things that can be clearly defined should be clearly scoped
* Esther Brunner, Zeix: Frontend Dev, also professionally focused on accessibility, manages the Twitter account of ADG.

### New team member
Reto Inniger: will be link to the foundation in the future, takes over Joshua’s position at “Access for All”

## Review of Go-Live

About 100 people were present at the event. About half of them were “new faces”, which is very positive. 

## Feedbacks to the guide

Color change in the background when scrolling down is very irritating. 
* The person who gave the feedback was unequivocal. Effect was later adjusted so that the background color changes very quickly. It’s not quite clear what exactly causes the problem, but she was very clear that it caused her headaches and that she therefore can’t use the ADG
* Color was originally used to color-code the four parts.
* Irritation is certainly present. It's not standard. In the context of a11y, that would be more of a disadvantage. Orientation towards standards is a core principle of the ADG.

Positive feedback from someone from Google (a11y expert): liked the design, liked the color change, thought it was very clever. Sort of a counter feedback to the previous one.

Very positive feedback from a blogger: 
* Reads well
* Not too technical so that people without a technical background can understand it. This is exactly the goal of this guide!

[Question on Twitter](https://twitter.com/wcagtest/status/1007877462821425152). Is it good if resources like the ADG say that ARIA is used very cautiously? 
* Differentiation between short-term and long-term
* Short-term: The aim is to develop solutions that work *today*.
* Long-term: ARIA should be fully supported everywhere
* We certainly don't want to build up a counter-position to the standard bodies or to ARIA!
* Ideally, people there should also contact browser vendors directly, either with bug reports or pull requests (Firefox), if support for something is bad…
* Chicken-Egg Problem

Github Stats
* 26 open issues
* 89 closed issues
* 3 open pull requests
* 37 closed pull requests

## New content

ADG is released in V1.0. Besides the content of the current ADG version there is also a lot of unfinished content. This is “stashed” in [Pull-Request 155](https://github.com/Access4all/adg/pull/155/files)

### Basics, Fundamentals
* **Colors and contrast:** see [Pull-Request 152](https://github.com/Access4all/adg/pull/152)
* **Pictures, icons, alt-text:**
    * **To Do:** Create ticket
* **Accessible email:** Thomas knows someone who has experience here. The foundation has no strong expertise in this area (HTML emails), but it is a sought-after topic. See [issue 98](https://github.com/Access4all/adg/issues/98)
* **High contrast mode:**
    * **To Do:** Create ticket
* **“Skip nav” links:** A classic case, which according to WCAG spec is not necessary, but useful in practice. See [issue 153](https://github.com/Access4all/adg/issues/153)
* **Best practices regarding content structuring:** There are lists, articles, sections, headings, etc. There are “official” best practices regarding when they should be applied. There are also best practices within the foundation, but they are not explicit. See [issue 146](https://github.com/Access4all/adg/issues/146)
* **Relationship to WCAG:**
  * **Fundamental question:** WCAG gets mentioned very little in the current ADG. The whole guide is WCAG-compatible, but this is not made explicit. The question then is how to integrate this. A 1:1 binding is probably not possible. And sometimes WCAG and ARIA specs say something other than ADG. However, the *relationship* between the two has to be made explicit.
  * In the short term: A page that clarifies the relationship between WCAG and ADG, so that at least there is clarity. Clarity is very important for users. Under no circumstances should there be the impression that the ADG is an alternative set of rules, somewhat different or independent from WCAG.
  * Long-term: integration of WCAG success criteria throughout the ADG, notably also the code examples section. This is very complex and labour-intensive.
* **Language handling:** Small things like the `lang` attribute. That should be somewhere in the guide, but it is not clear where to embed it. The guide is structured in relatively long and large content blocks, it’s a challenge to fit these smaller things.
  * We could create some kind of “HTML boilerplate” section where basic HTML semantics are handled.
* **Links vs. Buttons:** Should not really be necessary, but in practice there is still a need for it. So much semantically bad HTML is still being produced
* **DOM sequence**
* **Page titles (and notifications):** Maybe part of the aforementioned “boilerplate” page. Could also be a sub-theme of ARIA-Live-Regions.
* **Automated validation:** WAVE, axe, etc. There are more and more CLI tools and pipeline integrations that enable basic validation.

### More formats

These topics are fundamental extensions of the ADG’s scope.
* **PDF:** Constantly a hot topic. See also WCAG. 
  * [New guideline 1.4.10 of WCAG 2.1](https://www.w3.org/WAI/standards-guidelines/wcag/new-in-21/#1410-reflow-aa) requires that the content should automatically reflow e.g. when the viewport width or the text size is adjusted. That’s something PDFs can’t do. So in theory, PDFs could no longer be seen as accessible within the WCAG success criteria framework.
  * Nevertheless, PDFs will remain an issue for a long time. The general consensus in the group is that PDFs should be a fallback. In practice, it is often impossible to convert all PDFs into HTML.
  * **Position:** Not investing too much energy here. From an accessibility point of view, PDF probably has no future on the web. 
    * Would this be a section for the Knowledge Section?
    * Or under the title "Electronic Documents", a kind of collection of other formats.
  * Regarding PDFs we only refer to WCAG today (formerly also [PDF UA](https://www.pdfa.org/pdfua-the-iso-standard-for-universal-accessibility/))
* **SVG:** E.g. information graphics and diagrams. If you could now create an example in the examples section.
* **EPUB:** How can you do that with ARIA?

### ARIA / complex JavaScript applications in general
* **Fundamental question:** What position does the ADG take towards “single page applications” (SPA)? In practice, many companies build complex SPAs based on specific frameworks such as React, Angular, Vue, etc. We could create an area that specifically focuses on these frameworks.
* **ARIA application role:** Is there a moment when it makes sense to use this role? e.g. for electron applictions
* **ARIA live regions:** Another change in WCAG, see [guideline 4.1.3 of WCAG 2.1](https://www.w3.org/WAI/standards-guidelines/wcag/new-in-21/#413-status-messages-aa). Status updates without focus updates.
  * Currently the ADG promotes the ARIA role `alert`. One can already do a lot with this, however it’s effect varies from platform to platform. Still, based on experience, this is often the best solution. 
* **Idea:** Advanced evaluation of compatibilities, 3rd party widgets. See [issue 128](https://github.com/Access4all/adg/issues/128)
  * The ARIA Specs are very open, which makes it difficult to present a “perfect” solution. 
  * There are several existing implementations that you can check and comment on. This has been done before, with mixed results.
  * Good examples can become obsolete again -> Publish test results with date
  * Place a note: Take nothing for granted with ARIA
  * Ideal scenario: There are clients who would like to have certain components tested by the foundation. But who could then actually test it?  
* **More JavaScript widgets**
  * Captcha
  * Asynchronous chat
  * Scrolling pages: mainly regarding focus. You scroll down, but the keyboard focus stays on top. Once you press tab the page jumps
  * Min-max slider
  * Image zooming
  * HTML 5 inputs: e.g. date pickers, slowly but surely available natively today. What do you recommend for developers?

### Multimedia/Content
* **Audio:** Transcripts
* **Video:**
  * Subtitles and audio descriptions
  * Which 3rd party players are recommended? E.g. can we recommend the YouTube HTML5 player?
* **Simple Language:** Not a common topic in the foundation. 

### More bookmarklets
* **E.g. “Screen-Reader-Preview”** would display the content of the website in the way a screen reader sees it: Sequential, alt-text, visually hidden elements shown, etc.
* Generally it would be good if there were more evaluation possibilities that do not require a VM and a screen reader, at least in the beginning.

### Mobile
* Was also a frequent feedback. Should be taken up soon
* Code examples in the ADG have already been tested on mobile devices. Now it would be necessary to publish those testing results alongside the ones for desktop and verify them again if necessary.
* Differentiation between desktop and mobile screenreader. This distinction should now be introduced into the content. Whenever a screenreader is mentioned it should be clear whether it’s a desktop or mobile screenreader or both.
* Mobile screenreaders are good for beginners. Every person has this on their mobile phone, gestures are limited. There are differences between the OS
  * iOS is relatively simple, there is VoiceOver and that’s it
  * On Android, however, there are different OS implementations with different versions of TalkBack. The ecosystem is extremely fragmented. 
    * **Question:** Which TalkBack version would we use as a reference? 
    * **To Do:** Check with the foundation.

### General information about content and structure
* We should generally avoid exceptions whenever possible. Don’t focus on “browser hacks” in the examples (E.g. “for JAWS on Firefox do xyz…”)
* **Question:** How do people find content? Especially if they don't even know what they are looking for?
  * Naming of links and navigation items: How self-explanatory do they have to be?
  * I guess people aren’t looking for specific keywords like “describedby”. Must be done via use cases. 
  * Tagging? Like e.g. on stackoverflow
  * Or an intro guide for different target groups (which then would also have to be maintained, obviously)
* **Question:** Video tutorials. Are there people who are interested or experienced in this field?

## Editorial process and quality assurance

### Responsibilities, editorial process
* The ADG is designed like a book that can be read from beginning to end. Inserting new content therefore requires conscious decisions about placement within that context. Content also shouldn’t repeat, therefore it has to be checked whether new content already exists.
* –> Needs an **editorial office** that prioritizes and structures the content
* –> Needs **quality assurance:** related to technical concerns and code as well as content
* Who can do that? The community does vetting and pre-editing, but Access for All has the last word. However, the Foundation does not have the capacity to edit large texts. This means that preparatory work has to be done.
  * Joshua also sees a role for himself in training people and pre-editing content. But he’s not supposed to be the only person doing this. Besides, he'll be absent from October.
* We have the same problem here as many voluntary activities: It takes a drive, an occasion. Structure could help here
  * Create editorial plan, assign topics.
  * The “Contributing” section should describe clearer guidelines. For both editorial content and code (e.g. no jQuery)
* **Fundamental question:** Should we always add new content on the ADG or reference existing resources? Can external resources be targeted specifically enough? How do we make sure that those external resources are also up to date? Or could external resources be linked under “further information”? **Position:** In principle, you should not close yourself off from this, we should include external resources.

### Process
* **Decision:** Generally we create Github tickets for new content (label: content) just as we do for code. Like this Github stays the central and public platform.
* The content not included in version 1.0 but now available on Github in [Pull-Request 155](https://github.com/Access4all/adg/pull/155/files) could be prioritised.
* If someone has an idea, it would make sense to check with the community/editors before writing all the content. Like this we avoid wasted efforts.
* The principle of dual control applies. Once content has been captured, at least one other person takes time to conduct a thorough review. Afterwards one can approach the foundation
* **Question:** What about code examples? Sooner or later, the community and contributers should also have the ability to perform screen reader testing. So that the foundation only has to carry out a final testing at the end.
* **Git:** We have a master branch. It might also need a development branch that contains a relatively stable next version. It can also be public as long as it is clearly marked as Work in Progress or Draft.

Joshua presented his [Pull-Request 152 about a new colour contrast chapter](https://github.com/Access4all/adg/pull/152) as an example of new content

## “The alliance”, Spreading the Word, Fundraising

The alliance has developed over months during the initial development of the ADG. This first milestone has been reached. What happens now? Simply having information out there is not enough, we need *change*, it must influence the practitioners. Adding more content that no one reads is pointless.

### What is the alliance?
* Formally/legally, the Alliance is not an entity. A fixed membership in an association, with members etc. was discussed, but ultimately opinions diverged. E.g. Liip did not want to make a binding commitment.
* The participating agencies contributed developer days. That was the membership mechanism, so to speak.

### Further development and impact
* If we want to expand, we need marketing. Longer-term success on a broader scale requires resources.
* **Impact level 1:** Proactively approaching large companies. Patronage. E.g. for larger associations (ZFA, etc.) which do not contribute on a technical level but which would be visible as patrons. An investment in the health of the wider ecosystem
  * This in turn would require a clear entity as a formal interface to those organisations/partners. Would need to have its own bookkeeping etc. e.g. an association or a simple society. If an association is founded, not all of those involved need to be members, but the association itself must exist.
  * The alliance would contribute development work and sponsors would commit to providing funding.
  * Who? Digital Switzerland, Swisscom, SBB, etc.
* **Impact Level 2:** Individual companies themselves in their environment
* **Impact Level 3:** Initiate a cultural change *within* the individual companies. At least in the member companies of the alliance there should be a change. This is the minimal impact that we need to see, also kind of like a “proof of concept” that this can actually work. Here as well, people can exchange ideas and spread strategies/knowledge within the alliance. This exchange of knowledge can also be part of alliance's activities. 
  * Zeix: Esther is officially “delegated” by the company for this project. She is also involved in internal coaching efforts, building up component library, etc.
  * Nothing Interactive: René is strongly involved, internal products and the own website are good training projects. 
* Spreading the ADG and the topic of accessibility in the market. If potential customers have the ADG on the radar, if they understand who the members are and what it means, it could create demand (companies can include their alliance membership in offers, clients would go to the ADG for search for agencies)
* User Tracking/Analytics
  * It would be important to know who’s actually accessing the ADG
  * **To Do Thomas:** Clarify internally with Unic which legal steps one would have to take regarding analytics (cookie consent, GDPR, etc.)

**Where to invest the most energy now?** Add more content? Spreading the word about the ADG?
* These are different tasks that have different timelines and different responsibilities
* **Short- and medium-term:** Further development of content
* **Medium-term:** Establishing communication and connections with associations
  * Twitter: Esther will continue to manage the Twitter channel. 
    * Automatic tweets to different content parts of the guide. 
    * Retweeting other resources to grow the network.
    * Direct feedback in conversations on Twitter (inserting ourselves… maybe not always well-received)
  * Bernhard also sees potential to get involved: building up connections. 
* We have no running costs at the moment, i.e. we also have some time. 

**Guarantee that the contents are up to date:** ADG content should be marked with a date. It should be clear when a page was last updated. Or does it need even more obvious signaling? e.g. like Wikipedia where the system flags a page that hasn’t been touched in a long time? For now that particular problem isn’t here yet because the ADG is still so new.

Joshua's **Vision of the Alliance**
* Participating companies have knowledge carriers who are in direct contact with the foundation.
* Markus and Joshua are in-between, as mediators, etc.
* The alliance is a network, a community that creates synergies where you can only call and exchange ideas.

## Joshua’s absence

Joshua will be absent from October without a fixed date of return. He will check in (remotely) from time to time, but otherwise he won't organize or carry it. 

**Question:** How do we deal with it? 
* We need to know what Joshua does. Then we can define fallbacks for the individual responsibilities if possible.
* Next hackday, we can discuss this in more detail. I’m sure it would be good if Reto Inniger would also be present.

## Next steps

### Topics

#### Meta-level
* What new content types should be included in the ADG? (Frameworks, ARIA widgets, PDFs, SVGs, EPUB,...)
* How to continue without Joshua?

#### Content
* Introduction
  * Esther: Basic **Relationship between ADG and WCAG**. 
  * Joshua: **Guide for Contributers** (process for content and code) –> should be published on Github, but can be linked in the ADG
* Knowledge
  * Joshua: **Colour Contrast** (Existing [Pull-Request 152](https://github.com/Access4all/adg/pull/152)). Revise and review.
  * Thomas: **Automated validation?** (WAVE, axe, etc.)
  * Joshua: **Mobile Screen Readers:** Operation, distribution, etc. analog to desktop screen readers
  * Joshua: **Extending the existing ARIA part:** Make it clear that we are not fundamentally opposed to ARIA.
* Examples
  * Markus: **HTML Boilerplate:** Basic knowledge for valid HTML (long attributes, meta tags, user zoom, etc.) 
  * René: **JS-Frameworks.** Initial research and a first summary draft.
  * **ARIA Live-Regions** (instead of just role `alert`): compatibility, meaning, etc.
  * Esther: Linking code examples to **WCAG success criteria** (suggestions for how to do this in a meaningful way)
  * Joshua: **Mobile screen readers:** Perform testings and expose results (new and existing).
  * Thomas: Contact person who offered to contribute content for email and ask them to create a first draft. See [issue 98](https://github.com/Access4all/adg/issues/98)

##### Communication/Marketing/Financing
Esther and Bernhard: First strategic planning how to set this up, presentation on the next hackday

### Next hackday
* September 27, 2018 (before Joshua takes off)
* 09:00-17:00 if possible
* At Nothing Interactive, Kirchstrasse 175, 3084 Wabern, Germany.
* Topics
  * Editorial planning
  * Presentation of a first communication/networking strategy
  * Fallbacks for Joshua