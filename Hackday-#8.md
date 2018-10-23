Anwesend: Esther Brunner, Jürgen Rudigier, Andreas Mösch, Josh Muheim, Markus, Reto Inniger, Lea
Abwesend: Donato, Rene Stalder, Anika, Thomas Jaggi

## Organisation Hackdays
* Location und Ort
* Community building
* Short presentation
* Every two months seems to be fine
* Donato suggested to doodle next events
* Silvia from access for all wants to know the next two dates

## Organisation next hackney by Markus Graf
Location wird von der Stiftung zur Verfügung gesetzt. Markus organisiert den Hackday.

## Anika de Mayer
Kann leider nicht teilnehmen interessiert sich aber für den ADG. Sie ist Schweizer Gehörlosenbund. Josh nenn dies als Beispiel für Cummunybuilding.

## Vorstellungsrunde
* Jürgen Rudigier von hinderlingvolkart 
* Esther Brunner Zeix AG als Frontend Developerin
* Andreas Nothing Interactive als Designer
* Rene Stalder von Nothing Interactive als Frontend Developer (Abwesend wegen Krankheit)
* Reto Access4all wird seitens der Stiftung der Ansprechpartner für den ADG
* Lea. Früher Webmasterin für Gehörlosenverbund. Will an sensibilisieren für Accessibility arbeiten als eigenes Projekt. Sieht sich als Schnittstelle als Projektleider, Kommunikationsschaffende und User.
* Markus Graf, Accessibility Doctor als Partner von Josh

Rebranding, soll es nur ein Developer guide sein, oder soll es auch Themen ausserhalb des Entwicklers geben. 

## Re-branding?

Vor dem Workshop an der Frontend-Konferenz wünschte Silvia man solle den Brand Accessibility Developer Guide rebranden da zu lang und zu komplex, insbesondere domain. Inhalt ist nicht mehr exklusiv für Entwickler, für Designer oder Projektleiter etc .Verschiedene Vorschläge für Domains unter https://github.com/Access4all/adg/issues/31. Lea meint mein könnte auch eine .ch Domain nehmen um Swissness zu verkaufen. Josh schlägt .io Adressen vor, er meint man solle international bleiben und nicht im eigenen Gärtchen bleiben. Andreas meinte man könnte auch mehrer Domains machen. Andreas meint aber auch, dass man sich abgrenzen soll und nicht zu weit öffnen. Da kommt vieles sicher von der Stiftung mehr Impulse. 

## Project status
Josh stellt GitHub statistiken vor. Viel hat sich nicht getan.

Markus fragt ob WIP wirklich so gewünscht ist. Vorteil seien die Vorschau für Testing, funktioniert aber nur für offene Requests. Ist das Akzeptabel? Ja es ist ein pragmatischer Wert. WIP muss nicht angeschaut werden, erst wenn kein WIP mehr dran ist sollte der PR angeschaut werden.

## Received feedback
Sehr gutes Feedback für Workshop an der Frontend Conference von Josh. ADG wurde in den Slides verlinkt je nach Thema. Teilnehmer wurden aufgefordert die Themen des ADG zu lesen. Kann man unterschiedliche Nutzer in unterschiedlichen Art und Weisen in den Guide einweisen?

Lea: Workshop war intensiv und sehr Technik orientiert. Techniker können es aber verstehen nicht warum. Sie kann nun das Thema besser erklären weil sie versteht warum.

Markus: Inhalt sehr gut, technisch aber anspruchsvoll am Nachmittag. Viele waren etwas überfordert. Gut war aber die Unterteilung in Meilensteine die als CodePen und Pullrequests zur Verfügung gestellt wurden. 

Josh zeigt einige slides und erklärt den Ablauf des Nachmittags des Workshops. Mit den PR kann man gut einen Diff machen. Insbesondere Meilenstein 3 zeigt schön wie man bestehenden code für accessibilty optimieren kann ohne dass sich der Code stark ändert. Fazit: Accessibility sei ein kleines Thema wenn man es bereits gut macht.

Andreas fragt ob preprocessor languages ein Problem war. Josh, ja, darum wurde noch eine Version mit einer kompilierten Version zur Verfügung gestellt.

Fazit: wir brachen sauberes HTML ohne schnick schnack. Etwas javascript und aufpeppen mit css. Wenn man es sauber macht braucht es weniger JS und CSS um etwas zugänglich zu machen.

Als nächstes mal würde Josh das Javascript bereits zur Verfügung stellen und nur eine kleine Aufgabe stellen. Die Teilnehmer mussten sich zulange mit 

Reto zu Feedback des ADG: Wenn es nicht um Entwickler geht kommt immer das sie es vielleicht nicht verstehen. iOS bug war ein Problem. Jürgen schaut sich das nochmals an. 

## Allience

Was ist es, was soll es sein? Momentan existiert die Allianz als Idee, als einvernehmliche Zusammenarbeit. Vision von Josh ist dass die Allianz ein sich gegenseitig unterstützendes Netzwerk ist. Slackchannel könnte ein kumulativer Punkt sein. Stiftung als Kontrollorgan und zentrale Säule die entscheidet wohin es gehen soll. 

Was könnten die Kriterien für bestehende und neue Members sein?
Drei Säulen: Stiftung, Agenturen und Sponsoren (beispielsweise Firmen die auch international tätig sind). Zusätzlich sollten laut Esther auch noch die Dachverbände der Behindertenorganisationen einbezogen werden.

* Rotation des Leads
* Collaboration on content or infrastructure
* Spreading the word

## Status of work in progress contents

Letztes Mal wurden viele kleine Pakete neuer Inhalte definiert als working groups. Neue Inhalte werden gebündelt als release eingeführt. Branch ist releases/1.1 und es gibt ein entsprechendes Projekt auf Github.

### Colors und Contrasts
Von Josh als final vorgestellt https://github.com/Access4all/adg/pull/152. Josh hat noch ein Punkt eingefügt um den Punkt um zu zeigen wo man im Menü ist. Wer soll den Reviewen? Community Reviewd dies? Generelle Überprüfung. Esther: Grafiken sollen klarer gekennzeichnet sind welches dos sind und welches don’t. Badge oben rechts welcher hinweist ob das jetzt gut oder schlecht ist. Josh: Man könnte es ähnlich machen wie bei den Beispielen wo es im Titel steht. Man sollte sich generell aber noch überdenken wie es aussehen könnte, da auch bei den Bad examples nicht immer klar ist dass es schlecht ist. Beispielsweise weil der Hintergrund grün ist, obschon es schlecht ist. Jürg; Bildprozessor für gut oder schlecht Badge verwenden? Andreas wird das review übernehmen, kann es aber nicht grad in den nächsten Monaten machen. 

### Aria is a good thing
Letztes mal wurde die Besorgnis geäussert, dass wir aria zu kritisch behandelt wird. Josh fasste den Auftrag das etwas neu zu formulieren. Es wurde inhaltlich überarbeitet die zeigt wo die Herausfordungen sind. Diverse Formulierungen wurden aufgeweicht und optimiert. Man könnte sich überlegen den Inhalt in zwei teile aufzuteilen. Links zu bugtrackern könnte man noch hinterlegen.

Brauchen wir noch einen Rewrite url wenn wir Inhalte verschieben? Jürg: Gibt es eine Fehlerseite? Josh: Custom 404 Fehlerseite auf netlify einrichten. Jürg übernimmt das. https://github.com/Access4all/adg/issues/175

Review: Übernimmt Esther, kann aber nicht sagen, wann das sie dazu kommt.

Esther hat noch eine Lane „Review“ im Projekt erstellt.

Andreas fragt noch wie das mit dem Review auf Github funktioniert? Josh zeigt kurz wie man die Änderungen anschaut und in der Zeile kommentiert. Man kann aber auch das Review Feature nehmen und mehrer gleichartige Änderungen zusammenfassen.

Esther will noch wissen wer ihre PR reviewt? Es ist da noch kein Content vorhanden, lediglich das Issue https://github.com/Access4all/adg/issues/161 Markus stellt sich zur Verfügung.

### Mobile screen reader
Nachfrage zu diesem Thema sehr hoch. iOS und Talkback wird thematisiert. Inhaltlich fast 1:1.  Josh stellt den PR vor. 

Reto: Seit iOS 11 is 3x Home-Button standardmässig aktiviert.
Josh: Unter Android sollte noch der Punkt speach Output erwähnt werden.

Josh: Sollte Mobile vor Desktop ins Setup? Der Einstieg über Mobile scheint einfacher weshalb Josh Mobile zuerst machen will. Mehr Gesten sollen erklärt werden. Beispielsweise den Vorhang für iOS. Wie gehen wir um mit iOS und Android? Sollen wir zwei „Bereiche“ machen oder einen in dem Unterschiede hervorgehoben werden? Wer soll das weiter entwickeln? Josh schlägt vor dies durch die Stiftung weiter bearbeiten zu lassen. Gerade weil Petra viel Erfahrung im Umgang mit Talkback hat. Reto koordiniert es gegenüber der Stiftung.

### Automated validation
Thomas jaggi verlässt unic und macht sich selbständig. Stellvertretung? Er hat sich für diesen Hackday abgemeldet. Josh denkt er wird am den nächsten Hackdays wieder teilnehmen. Markus wird bei ihm für den nächsten Hackday nachfragen.

### Accessible Emails
Hier wollte Thomas einen Kontakt zu jemandem 

### Html Boilerplate (Markus)
* Issue: https://github.com/Access4all/adg/issues/168
* Pull-Request: https://github.com/Access4all/adg/pull/174
* Idee: Grundstruktur einer Website mit Fokus auf Accessibility. Auch eine Art Reminder für die Leute, dass eine saubere Grundstruktur wichtig ist und weshalb.
* Alles eine Seite «HTML Boilerplate» unter Examples. Dieser Bereich kann sehr schlank bleiben.
* Aktuelle Punkte
   * Sprachattribut
       * Sicher setzen für das ganze Dokument. Kann auch pro Element ein lang-Attribut setzen, allerdings nicht übertreiben, nicht für jedes einzelne Wort in anderer Sprache ein neues lang-Attribut setzen.
       * Auch noch erwähnenswert: das automatische Sprach-Switching ist bei Screen-Reader nicht konstant implementiert. Verschiedene Screen Reader verhalten sich verschieden und verschiedene Arten von Informationen werden verschieden behandelt (Content vs. Meta-Informationen)
       * Frage: Was ist mit Alt-Text für Bilder?
       * Entscheid: Im Boilerplate muss nur stehen, dass es ein Language-Attribut braucht. Mehr Details zu Sprachattributen in verschiedenen Kontexten sollten eher auf eine separate Seite unter Examples.
       * Reto: In der Praxis verwenden erfahrene Nutzer_innen nie die automatische Spracherkennung, da die Implementierung so wenig verlässlich ist. Da ist man schneller mit manuellem Ändern von Sprachprofilen.
   * Title-Element
       * Titel kann auch für sonstige Dinge verwendet werden z.B. Validierungsfeedback. Der Titel wird immer als erstes vom Screen-Reader gelesen. Über diesen Mechanismus kann man also auch z.B. Statusmeldungen ausgeben.
       * Frage: Wie fest sollen wir das im Kontext vom Boilerplate erwähnen? Ist nicht Teil vom Boilerplate. Man könnte stattdessen auch eine eigene Seite für «Title» bei Examples einfügen (analog Tables, etc.)
       * siehe auch Kommentar von Joshua: https://github.com/Access4all/adg/issues/168#issuecomment-419464212
   * Viewport-Settings für mobile Geräte
   * Weiter Punkte? z.B. minimale Grundstruktur wie Header, Footer, etc. Wird z.T. schon behandelt unter Headings, Semantics etc. Da kann man darauf verlinken.

## Javascript Frameworks (Rene)
Rene hat hier eine PR gestellt und auch aktuelle Blogposts verlinkt.

Josh: Hadert mit dem relativ neue Themen so beschrieben werden? Es geht etwas gegen die Idee möglichst langlebige Inhalte im ADG zu generieren? Vielleicht müsste man es in einem anderen Format bringen wie ein Blog etc. 

Jürg: man könnte Medium Artikel verfassen und dann dort auch Werbung dort zu machen für den ADG.

Josh: So können wir aktuelle Artikel „extern“ verfassen und den Austausch fördern.

## User Testing (Andreas)
Momentan kein Ticket auf Github. Seite muss getestet werden von Usern welche die Seite auch wirklich nutzen. Was wollen wir testen und mit wem? Idealerweise würde man erst analytics verwenden. 

In einem ersten Schritt was wollen wir herausfinden und im zweiten mit wem? 

Wen wollen wir testen? Wollen wir nur Entwickler angehen oder sollen wir andere Gruppen miteinbeziehen. Menschen die Inhalte fürs Web machen, also Designer, Content Manager oder PR Leute. Lea: PDF Dokumente zum Download sei ein grosses Thema. Wir müssen uns auf eine Personengruppe konzentrieren, wir können so ca. 4 Personen befragen. Es soll sich auf Frontend Entwickler fokussiert werden.

Josh: Oft ist die Situation dass ein Projekt fertig nun soll die Seite noch Barrierefrei gemacht werden. Ob er nun sich auf eigene Faust da einarbeiten kann mit dem ADG? Die Frage kann in diesem breiten Rahmen nicht gegeben werden. Auf einem kleinen Niveau kann man aber versuchen herauszufinden wie gut der Inhalt vermittelt wird.

Markus: Es gibt auch verschiedene arte von Entwicklern. Auf welche sollen wir uns fokussieren? 
Andreas: Beispielsweise auch Angular Entwickler. Wie Rene sagt sind SPA ihm wichtig. Geht das anderen auch so?

Josh: Was könnte das Resultat des Tests sein? Beispielsweise Nutzerweiche?
Andreas: Was wir nicht können ist sagen was die Leute besser haben wollen, meist wissen sie es selber nicht. Aber wir können eine allgemeine Verbesserung uns überlegen. 

Andreas: Könntest du mitarbeiten? Was würdest du tun um herauszufinden was du beisteuern willst? 
Josh: Beispielsweise Contribution im Foster verlinken. Ein weitere Punkt bei diesen Toplevel Thema: Ob die Leute auch besseren Code schreiben und besser Programmieren wenn sie zugängliche Produkte machen? Oder ob sie denken „Ach auch noch etwas zum lernen“. 

Andreas macht ein Github ticket mit seinen Notizen.  

Wer ist Joshuasony? @markus: https://www.puzzle.ch/de/blog/articles/author/jschaer anschreiben und für den nächsten hackday anmelden. https://github.com/Access4all/adg/issues?utf8=%E2%9C%93&q=is%3Aopen+is%3Aissue+commenter%3AJoshuasony

Markus geht auf Puzzle zu und fragt was sie machen wollen? See https://github.com/Access4all/adg/issues/157

## Defining contribution guidelines
Wurden nicht näher behandelt.

## Raising funds?

Bernhard heiser ist ausgetreten und hat sich entscheiden das Thema Accessibility zu verlassen. Seitens der Stiftung sollen über den Bund Gelder Akquiriert werden in einem Grösseren Netzwerk. Stiftung hat ein Projekt mit neuer Checkliste für WCAG 2.1 Dort wird versucht auch der ADG zu verknüpfen.

Esther: Was erwarten wir von Firmen die Sponsoren werden wollen? Welche Abstufungen? Wie werden Sie sichtbar? Wie lange soll die Gönnerschaft dauern.

Bisher ist hier nicht viel passiert. Es wäre sinnvoll wenn die Stiftung den Lead übernimmt um Sponsoren zu suchen.

Esther: Kickstarter Projekt für Internationalisierung. Vielleicht könnte man auch vom Bund Gelder dafür einfordern insbesondere wenn es vom Bund verwendet werden. 

Reto: Wenn aber Gelder für solche Projekte fliessen müsste die Weiterentwicklung auch finanziert werden.

Josh: Man müsste aufpassen, dass sich komplexere Inhalte einschleichen die man sonst nicht haben will. 

Jürgen: Wichtig, dass man auf der Seite wenigstens erwähnt, dass wir Sponsoring wollen und welches die Kriterien sind.

Josh: Eine Möglichkeit dies einzubauen wäre bei Contribution.

## User testing (Noting Int.)

## Next 2 hackdays!

Die Idee ist alle 2 Monate einen Hackday zu machen. Erster Termin Ende November, zweiter Termin ende Januar. Markus Doodle mit fixen Tagen.

Woche 47, alle ausser Dienstag als Doodle. Woche 4 Januar 19 ganze Woche als Doodle. Josh macht noch eine Liste für Markus mit allen Adressen die Involviert sind.

Wo wollen wir so allgemeine Dateien verwalten? Confluence? One-Drive? Google Docs Folder? Josh sendet alle seine Daten an Markus.

Aufgaben für nächsten Hackday: