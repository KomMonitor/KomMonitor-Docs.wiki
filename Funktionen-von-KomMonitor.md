<p align="justify">KomMonitor verfügt über gängige Analysetools zur Interpretations- und Entscheidungsunterstützung verschiedener Daten. Neben der Auswahl der Indikatoren und Georessourcen in Form von Points of Interest, Lines of Interest sowie Areas of Interest verfügt KomMonitor über eine Reihe an verschiedenen Funktionen die hier vorgestellt werden

## Darstellungsfilter

<p align="justify">Darstellungsfilter befinden sich hinter dem Button  . Hier können verschiedene Darstellungsfilter angewendet werden, die sich auf die kartografische Darstellung auswirken. Hierzu zählen Wertebereichsfilter inklusive einer dynamischen Schwellenwertklassifizierung sowie Räumliche Filter 
Über den Wertebereichsfilter können die angezeigten Raumeinheiten anhand der Wertausprägung des angezeigten Indikators gefiltert werden. Dazu kann der Schieberegler an dem minimalen und maximalen Werten nach rechts oder links geschoben werden. Alternativ kann die untere und/oder obere Grenze auch als Zahlenwert eingetragen werden.  Eine weitere Option ist die dynamische Schwellenwertklassifizierung, bei der ein spezifischer Wert definiert werden kann, der die Indikator-Darstellung in zwei Bereiche unterteilt (oberhalb und unterhalb des Schwellenwerts) und entsprechend farbig darstellt.  
Je nach Fragestellung sind mitunter nur einzelne Teilbereiche der Stadt oder einzelne Städte eines Kreises von Interesse. Räumliche Filter ermöglichen eine einzelne Betrachtung dieser Teilbereiche. Dabei gibt es einerseits die Möglichkeit, alle Raumeinheiten unterhalb einer übergeordneten Raumeinheit zu wählen (bspw. alle Stadtteile in einer Stadt oder alle Baublöcke in einem Stadtteil). Diese können mit einer einfachen Drag & Drop Liste ausgewählt werden. Eine zweite Möglichkeit besteht darin, anzuzeigende Features manuell zu selektieren. Dazu können einzelne Bereiche der Kartendarstellung (bspw. verschiedene Stadtteile) durch einen Mausklick für die räumliche Filterung ausgewählt werden. Ein Klick auf den Button „Selektion durchführen“ wendet die räumliche Filterung auf die Selektierten Features an.
Wenn die Räumliche Filterfunktion angewendet wird, passen sich nicht nur die kartographische Abbildung, sondern auch Klassifizierung und Wertebereiche sowie Diagramme und Exportfunktionen an den gewählten Ausschnitt an. Diese Anpassungen können jedoch durch einen Klick auf den oberen Togglebutton   (gefilterte Features temporär aus Datensatz entfernen) deaktiviert werden. 


***

## Zeitliche Bilanzierung

<p align="justify">Daten können in KomMonitor in der Regel für mehrere Zeitabschnitte betrachtet werden. Eine Besonderheit bietet dazu die Bilanzierungsfunktion, welche eine zeitliche Trendbetrachtung der Indikatorenentwicklung ermöglicht. Dabei kann vom Nutzer eine beliebige Zeitperiode ausgewählt werden. Als Ergebnis erhält man eine Unterteilung in sinkender und steigender Entwicklung. KomMonitor verfügt zudem über eine Darstellung, welche die Trendentwicklung in Form eines Liniendiagrammes visualisiert. Zur Trendberechnung kann in KomMonitor zwischen einer linearen, exponentiellen und polynomialen Herleitung gewählt werden. Des Weiteren sind statistische Merkmale der gewählten Trendbetrachtung hinterlegt. Hierzu zählen beispielsweise Standardabweichung, Varianz, Mittelwert und Median sowie die Art des Trendverlaufes

***

## Statistische Diagramme

<p align="justify">
Diagrammdarstellungen zählen zu den relevantesten Funktionen zur Datenvisualisierung sowie zur Interpretations- und Entscheidungsunterstützung verschiedener Daten. Neben der Möglichkeit, die Daten in tabellarischer Form zu exportieren, bietet das System zwei Diagrammoptionen. Mit Hilfe des Säulendiagramms können Beziehung zwischen einer numerischen und einer kategorischen Variable dargestellt werden, bspw. die Anzahl der Bewohner in einem Stadtteil. Die Diagrammdarstellung ist dabei mit dem Kartenbild verknüpft. Um zeitliche Entwicklungen zu visualisieren, wird in KomMonitor ein Liniendiagramm benutzt, indem auf der X-Achse der Zeitbezug hergestellt wird. Die Datenpunkte werden dazu durch gerade Liniensegmente verbunden. Das Liniendiagramm weist zudem einen grauen Bereich auf, welcher den Minimal- und Maximalbereich des gewählten Datensatzes darstellt. Während so die dunkelgraue Linie die Entwicklung des arithmetische Mittels aller Raumeinheiten darstellt, kann anhand der Minimal- und Maximalbereiche einerseits die Größe des Werbereichs geschätzt werden. Andererseits können zeitliche Ausreißer respektive besonders auffällige Zeitabschnitte ermittelt werden.</p>

***
## Indikatorenradar
<img align="right" width="450" height="300" src="https://user-images.githubusercontent.com/57705514/100205899-fb285b00-2f05-11eb-83f6-f3646f9e7ad5.png">

<p align="justify">
Komplexe Sachverhalte und latente Phänomene bestehen oft aus mehr als zwei Grundlagedaten, die zum Teil gewichtet in den finalen Indikator einfließen. Mit Hilfe des Kartenbildes des jeweiligen Leitindikators lassen sich diese Daten nicht direkt ablesen. Hierzu schafft die Funktion „Indikatorenradar“ Abhilfe. Dabei können Raumausschnitte selektiert werden und einzelne Indikatoren ausgewählt werden, die sich im Anschluss in Form eines Netzdiagrammes aufspannen. Der Leitindikator "Attraktivität für junge Familien" stellt beispielsweise einen Summenindex aus der Erreichbarkeit zu vielen verschiedenen Infrastruktureinrichtungen dar, die für junge Familien potenziell relevant sind. Mit Hilfe des Indikatorenradars können zusätzlich zu dem Leitindikator auch das Abschneiden der Erreichbarkeit der einzelnen Einrichtungen abgelesen werden. Die untenstehende Abbildung zeigt die Kombination der Indikatoren "Anteil Bevölkerung ausschließlich deutscher Staatsangehörigkeit", "Anteil Bevölkerung mit doppelter Staatsangehörigkeit" und "Anteil Bevölkerung ausschließlich nichtdeutscher Staatsangehörigkeit" für die Stadtteile Essens in Form des Indikatorenradars.
</p>

***

## Regressionsanalysen

<p align="justify">Im Kontext der Datenanalyse von Monitoring können bivariate Sachverhalte auch in Form von Zusammenhangsanalysen untersucht werden, die sich mit dem Messen von Intensität und Richtung statistischer Zusammenhänge zwischen zwei oder mehr Merkmalen mithilfe von Kennzahlen beschäftigen (Eckstein 2012: 73). Da die Datensätze in KomMonitor immer in einem metrischen Skalenniveau vorliegen, wurde hierzu der Produkt-Moment-Korrelationskoeffizient nach Pearson genutzt.

***

## Erreichbarkeitsanalysen

<p align="justify">Neben der Beantwortung kommunaler Fragestellungen, die auf konkrete administrative Gebiete ausgelegt sind, ist es im Rahmen der Stadt- und Raumbeobachtung von hoher Bedeutung, auch Erreichbarkeiten beispielsweise zu wichtigen Infrastruktureinrichtungen zu untersuchen. Besonders im aktuellen Kontext von Mobilität und Verkehr zeugen gute Erreichbarkeiten von einer funktionierenden Infrastruktur in der Kommune. Auch in der Planung öffentlicher Einrichtungen sind Erreichbarkeiten, beispielsweise die fußläufige Erreichbarkeit von Kindertagesstätten in Minuten, wichtige Entscheidungsmerkmale zur Schaffung neuer Standorte. Kommunale Zielwerte, wie beispielsweise die Erreichbarkeit von Kindertagesstätten, können so anhand des Wegenetzes modelliert werden. In KomMonitor können Erreichbarkeiten einerseits in Form von Mobilitätsindikatoren (vgl. Metropolregion Hamburg 2017) für beliebige räumliche Aggregate beziffert werden andererseits verfügt KomMonitor über ein multimodales Erreichbarkeitstool, welches on-the-fly Analysen für unterschiedliche Verkehrsarten ermöglicht. Neben einer klassischen wegenetzbasierten Routingfunktion können so auch Isochronen für beliebige Punkte und Adressen sowie für bestehende POIs generiert werden. Das Tool basiert auf dem <a href= "https://openrouteservice.org/">"https://openrouteservice.org/"</a>.

## Utilities

<p align="justify">KomMonitor verfügt zudem über weitere Programm- und Kartenfunktionen, welche die Analyse von Geodaten vereinfachen. Hierzu zählt eine Suchfunktion, die an das Straßen- und Wegenetz geknüpft ist und eine genaue Standortsuche in der Kartenanwendung ermöglicht. Zudem können Hintergrundkarten ausgetauscht werden und Distanzen sowie Flächen im Kartenbild mithilfe einer Messfunktion ausgemessen werden. Besonders hervorzuheben sind die Exportfunktionen, die einerseits einen Export der dargestellten Daten in verschiedene GIS-Datenformate ermöglicht. Andererseits können erzeugte Karten, Diagramme und sonstige Abbildungen in gängigen Bildformaten exportiert werden. </p>
 