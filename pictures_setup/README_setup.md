1. V1

ESP was too big to fit on breadboard. To eliminate problems that stem from wrongly 
soldered pins I wanted to have a setup that comes pre-soldered. I brought a BME280
sensor from Chinese company SEENGREAT with wires attached to it and looked into the [documentation](https://github.com/seengreat/BME280-Environmental-Sensor) for the setup.

2. V2

Using ChatGPT I wrote a small [script](https://github.com/sycramore/ESP32_BME280_I2C_test) to establish the first connection to the sensor.
This would serve a) to test the connection with the Seengreat setup and b) to test
my own attempts at soldering the pins onto a smaller version of the ESP32-S3 and the sensor on a breadboard.

3. V3 - test setup

A test setup that has one ESP32-C3 soldered to a platine. The pins from the ESP go to four male Dupont cables where a newly soldered sensor can be plugged in and tested before soldering it to a platine. I connected the dots on the platine with solder to allow them to have current flowing to them. 

(auf Deutsch, TODO : englische Übersetzung)

Das Testsetup hat den ESP fest verlötet auf einer Lochrasterplatine mit 4 Kabeln, die die Pins des ESP mit 4 männlichen Dupont-Kabelenden verbinden. Diese sind via Loetbrücke zu den benachbarten Pins verbunden. Bei Anfertigung war mir nicht bekannt, dass man es a) eleganter machen könnte, wenn man kleine Kabel für die Verbindungen benutzt und b) ob der Ansatz überhaupt funktioniert. Die Intuition war, dass das Lötzinn elektrisch leitend sein muss. Eine Verbindung mit viel Lötzinn zwischen den Lötaugen herzustellen, erschien mir als erster Ansatz sinnvoll. Später bestätigte mir ein Freund mit mehr Praxis, dass der Ansatz durchaus gängig sei und als Lötbruecke bezeichnet wird. 
Die Lötbrucken sind in der Tat leitend und voneinander hinreichend getrennt, sodass benachbarte Loetaugen, die nicht verbunden sind, keinen leitenden Kontakt haben. Dies wurde per Multimeter ausgemessen. 
Das Testsetup selbst ist davon abgesehen noch ungetestet. Ich wollte ursprünglich den Versuchsaufbau vom Steckbrett auf eine festere Basis bringen. Da ich für das Testsetup erst einmal schnelle Ergebnisse sehen wollte, habe ich bleihaltiges Lötzinn verwendet. Dies hat deutlich bessere Flusseigenschaften als das gängige nicht bleihaltige Loetzinn, ist dafür aber giftig. Nach Kontakt mit bleihaltigem Lötzinn ist Hände waschen wichtig. In der Industrie ist meines Wissens nach bleihaltiges Zinn nicht mehr gängig, fuer Hobbyanwendungen jedoch legal im Ermessen der Person, die es verwendet.
Da dies für permanente Nutzung ungünstig ist und die verwendeten Kabel relativ lang und sperrig sind, habe ich das Testsetup erst einmal sicher verpackt und hier für die Fotos herausgeholt. 
Desweiteren hat der verbaute ESP32-C3 einige Schwierigkeiten beim Flashen. Bis ich dafür eine langfristige Lösung gefunden habe, benutze ich fuer Testsetups primär den ESP32-S3.

4. Was das Setup an sich zeigt

* Lötbruecke an sich ist leitend, wo gewünscht und nicht leitend, wo nicht gewünscht
* Kabelverbindungen halten und überstehen auch Transport im Rucksack (Platine eingepackt in geschlossene Plastiktüte, um Kontakt des Bleis mit der Umwelt zu vermeiden und danach eingewickelt in viel Stoff)

5. Was die nächste Version bekommt

* bleifreies Lötzinn 
* ESP32-S3 ohne Schwierigkeiten bei Booten und Flashen
* deutlich kürzere Kabel
* Kabel mit einer dicken Ader statt vielen feinen Adern, die verzinnt werden müssen, bevor man sie überhaupt durch die Lötaugen der Platine bekommt

6. Warum der Aufwand?

Ich habe mehrere Exemplare des verwendeten kleinen ESP und des Sensors besorgt - jeweils ohne angelötete Pins. Diese sind relativ billig, sodass ich hinreichend Ersatz habe, falls beim Experimentieren ein Bauteil kaputt gehen sollte. Desweiteren will ich mehr Praxis beim Löten bekommen und da ist das Anlöten der Pins die logische Übung. Ein Testsetup zu haben für die Sensoren ist weiterhin praktisch, um bei Fehlern besser feststellen zu können, ob diese beim Sensor liegen oder beim Mikrocontroller. Die gesamte Evolution des Setups ist eine sehr kleinschrittige Fehlerminimierung - vom fertig verlöteten Sensor auf Platine inklusive Kabel anbei - über die Version auf dem Steckbrett hin - zum späteren mobilen Setup auf Lochrasterplatine. Jeder Schritt eliminiert immer eine Fehlerquelle und zeigt mir außerdem, wie transportabel das gesamte Setup ist. Selbst die Version auf dem Steckbrett lässt sich in einer kleinen Stofftasche bequem im Rucksack transportieren und funktioniert weiterhin ohne Probleme. Bei Bauteilen fremder Leute richte ich mich selbstverständlich an deren Anweisungen für den Transport. Bei meinem eigenen Setup liegt die Risikoabwägung, falls etwas kaputt gehen sollte, jedoch bei mir. Da die Bauteile, wie o. g. recht billig sind, bin ich das Risiko eingegangen und habe mich entschieden, eine transportable Version zu haben, die ich überall hin mitnehmen kann, sodass ich auch unterwegs Dinge testen kann.