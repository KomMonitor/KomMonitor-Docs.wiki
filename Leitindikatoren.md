# Systematik
<p align="justify">Entsprechend der inhaltlichen Schwerpunktsetzung einzelner Themenbereiche des KomMonitor-Systems, folgt die Erstellung der sogenannten <b>Leitindikatoren</b>. Diese Leitindikatoren finden sich als Zusammenschau der eigenständigen Indikatoren im [Indikatorenframework](../wiki/Indikatorik) an oberster Stelle und bieten Antwort auf übergeordnete Fragestellungen. Sie bilden latente Phänomene ab, die nicht direkt gemessen werden können, und stehen damit für komplexe Sachverhalte, die durch die Verknüpfung mehrerer Basisdaten oder Indikatoren konstruiert werden können.</p>

<p align="justify">Unterscheiden lassen sich Leitindikatoren 1. und 2. Ordnung.
<b>Leitindikatoren 1. Ordnung</b> dienen dazu, multiple Problemlagen oder Auffälligkeiten innerhalb des Stadtgebietes kartographisch zu visualisieren. Bei den Leitindikatoren 1. Ordnung handelt es sich um die <b>Aggregation</b>, also die rechnerische Zusammenfassung einer Reihe von <b>Indikatoren 2. Ordnung</b>, die sich wiederum aus den eigenständigen Indikatoren berechnen.</p>

<p align="justify">Am Beispiel der Leitindikatorik für den Bereich <b>Demographie</b> zeigt sich entsprechend die Herleitung des Leitindikators 1. Ordnung <b>"Demographische Auffälligkeit"</b>. </p>

<p align="center">
<img width="800" alt="Abbildung_Wiki" src="https://user-images.githubusercontent.com/75479116/105069191-e689be80-5a81-11eb-8776-b1f3d89d7e53.jpg">

<p align="center">
Abb.1: Leitindikatorik für den Bereich Demographie
</p>

<p align="justify">Als Basis fungieren Indikatoren, wie beispielsweise die Geburtenzahl und Sterbefälle. Diese ergeben die natürliche Bevölkerungsentwicklung, welche als Indikator zusammen mit dem Wanderungssaldo in den Leitdindikator 2. Ordnung "Bevölkerungsentwicklung" eingeht. Aus den weiteren Leitindikatoren 2. Ordnung mit den Titeln "Bevölkerungsfluktuation" sowie "Auffälligkeit der Altersstruktur" kann anschließend mit Hilfe eines Aggregationsverfahrens der Leitindikator "Demographische Auffälligkeit" hergeleitet werden.</p>

# Aggregationsmethodik - Normierung
<p align="justify">Da die Werte der Leitindikatoren 2. Ordnung über unterschiedliche Variationsbreiten und Einheiten verfügen, ist es erforderlich, diese im Vorfeld der Aggregation zu Leitindikatoren 1. Ordnung zu normieren, was einer Verzerrung zugunsten/zulasten eines bestimmten Indikators entgegenwirkt.</p>

<p align="justify">Eine <b>Normierung</b> in Form einer einheitlichen Variationsweite der Leitindikatoren 2. Ordnung wird durch die Vergabe von Rangplätzen erreicht. Hierbei werden die Wertausprägungen aller Raumeinheiten für jeden Leitindikator 2. Ordnung in eine <b>Rangfolge</b> gebracht. Die Raumeinheit mit der inhaltlich am schlechtesten zu wertenden Ausprägung erhält dabei den Rang 1, wohingegen die Raumeinheit mit der besten Wertausprägung den höchsten Rang (n = Anzahl der Raumeinheiten) erhält. Damit sind die Variationsweiten für alle Leitindikatoren 2. Ordnung gleich. </p>

<p align="justify">Um nun im Weiteren für die Leitindikatoren 1. Ordnung letztendlich einen übersichtlichen, standardisierten Wertebereich zu erzeugen, werden die Werte der Leitindikatoren 2. Ordnung noch vor der Aggregation auf eine Skala von null bis 1 nochmals normiert, wobei der schlechteste Wert jeweils eine null erhält und der beste Wert eine 1 (<b>Min/Max-Normierung</b>). Anschließend können die Werte dann mit Hilfe einer Aggregationsfunktion zu den Leitindikatoren 1. Ordnung verknüpft werden. </p>

# Aggregationsfunktionen
<p align="justify">Je nach Zielsetzung eignen sich verschiedene Funktionen zur Erstellung der Leitindikatoren 1. Ordnung:</p>

* <p align="justify">Die <b>Minimumfunktion</b> eignet für den Fall zur Anwendung, Gebiete auszuweisen, die hinsichtlich nur eines einzelnen Leitindikators 2. Ordnung auffallen. So wird für jede Raumeinheit derjenige Wert der einbezogenen Leitindikatoren 2. Ordnung als Ausprägung des Leitindikators 1. Ordnung angenommen, welcher im Vergleich zu den anderen Werten der Leitindikatoren 2. Ordnung als am problematischsten erscheint. Durch dieses Verfahren wird somit die für die jeweilige Raumeinheit als am negativsten einzustufende Ausprägung der betrachteten Leitindikatoren 2. Ordnung angenommen. Diese Vorgehensweise ermöglicht es, auf einen Blick zu erkennen, ob Raumeinheiten in Bezug auf die Dimension eines Leitindikators 2. Ordnung als problematisch einzustufen sind.</p>

*  <p align="justify">Unter Zurhilfenahme der wohl bekanntesten Aggregationsfunktion, des <b>arithmetische Mittels</b>, werden alle Werte der Leitindikatoren 2. Ordnung aufaddiert und durch deren Anzahl geteilt. Im Unterschied zur bereits genannten Minimumfunktion gehen somit alle Werte aus den Leitindikatoren 2. Ordnung in den Indexwert mit ein, der damit schließlich ein Mittel aus allen Werten abbildet. Bei diesem Verfahren werden so, anders als bei der Minimumfunktion, die mittleren Ausprägungen in der Raumeinheit dargestellt, da sich positive und negative Wertausprägungen gegenseitig ausgleichen.</p>

<p align="center">
<img width="400" alt="Abbildung_Wiki" src="https://user-images.githubusercontent.com/75479116/104929329-06e34b80-59a4-11eb-92d7-1d9686f33d69.jpg">



* <p align="justify">Das <b>geometrische Mittel</b> wird als weitere Mittelwertfunktion ebenfalls durch die Einbeziehung aller Werte der Leitindikatoren 2. Ordnung gebildet. Grundlage hierfür ist jedoch die Verwendung eines multiplikativen Verfahrens. Die Multiplikation sorgt im Gegensatz zur Berechnung des arithmetischen Mittels (Addition) dafür, dass Werte, die gegen null gehen (also sehr negative Ausprägungen aufweisen) den Gesamtwert stärker 
beeinflussen und nur im geringeren Maße durch positivere Werte anderer Leitindikatoren 2. Ordnung ausgeglichen werden können. Besonders deutlich zeigt sich dieser Sachverhalt, falls ein Leindikator 2. Ordnung gleich null ist. In diesem Fall entspricht das geometrische Mittel zwangsläufig ebenso dem Wert null.</p>
<p align="center">
<img width="400" alt="Abbildung_Wiki" src="https://user-images.githubusercontent.com/75479116/104929770-9c7edb00-59a4-11eb-86c3-35bafbd2e3e6.jpg">


# Interpretationshinweise zu den Leitindikatoren 1. Ordnung
<p align="justify">Die Werte der Leitindikatoren 1. Ordnung resultieren aus einem Ranking von Gebieten innerhalb der Gesamtstadt in Bezug auf Werte der Leitindikatoren 2. Ordnung und können damit absolut gesehen (für sich) nicht inhaltlich interpretiert werden. Sie haben ihre Bedeutung als Rangplatz im Vergleich mit den anderen Gebieten innerhalb der Gesamtstadt. Je näher der Wert gegen null geht, umso auffälliger ist beispielsweise die demographische bzw. soziale Struktur und Entwicklung in einer Raumeinheit. In KomMonitor sollen innerhalb einer Karte immer die 10 Prozent der 
am problematischsten zu wertenden Gebiete (unterstes Dezil) ausgewiesen werden. </p>


# Links
* [Indikatorenframework](../wiki/Indikatorik)