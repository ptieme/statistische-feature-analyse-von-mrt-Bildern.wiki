<html>
<body>
<!--StartFragment--><h1 dir="auto">Ziel der Vierten Phasen war zu überprüfen</h1><p dir="auto">Ob die vorher extrahierten einfachen statistischen Merkmale nämlich Mean_Intensity, Variance_Intensity und Skewness_Intensity aus MRT-Bildern ausreichen, um zwischen NonDemented(gesund) und Demented(erkrankt) zu unterscheiden. Dabei sollte kein komplexes Modell, sondern bewusst ein einfaches, gut interpretierbares Modell verwendet werden.</p><p dir="auto">Die ursprünglichen Klassen (NonDemented, VeryMildDemented, MidDemented, ModerateDemented) wurden zu einer binären Zielvariable zusammengefasst: NonDemented = 0, Alle Demented-Klassen = 1</p><p dir="auto">Diese Transformation war notwendig, in einer binären Klassifikation durchführen zu können, wie sie für ROC-Analysen üblich ist.</p><h1 dir="auto">Aber stellt sich die Frage, warum logische Regression?</h1><p dir="auto">Die logische Regression wurde gewählt, weil</p><ul dir="auto" bullet="*"><li dir="auto"><p dir="auto">sie einfach ist,</p></li><li dir="auto"><p dir="auto">sie Wahrscheinlichkeiten ausgibt,</p></li><li dir="auto"><p dir="auto">sie gut interpretierbar ist,</p></li><li dir="auto"><p dir="auto">sie sich besonders gut für binäre Klassifikationsprobleme eignet</p></li></ul><h1 dir="auto">ROC-Kurve</h1><h2 dir="auto">Was zeigt die Roc-Kurve</h2><p dir="auto">Die ROC-Kurve zeigt, wie gut das Modell zwischen den beiden Klassen unterscheiden kann, unabhängig von einem festen Schwellenwert-</p><ul dir="auto" bullet="*"><li dir="auto"><p dir="auto">X-Achse (False Postive Rate -FPR)</p></li></ul><p dir="auto">Anteil gesunder Personen, die fälschlicherweise als Krank klassifiziert werden.</p><ul dir="auto" bullet="*"><li dir="auto"><p dir="auto">Y-Achse (True Positive Rate-TPR/Recall)</p></li></ul><p dir="auto">Anteil tatsächlich erkrankter Personen, die korrekt erkrankt werden.</p><h2 dir="auto">Bedeutung der Linien</h2><ul dir="auto" bullet="*"><li dir="auto"><p dir="auto">Blaue Linie: Leistung des Modells bei verschiedenen Schwellenwerten</p></li><li dir="auto"><p dir="auto">Gestrichelte Diagonale: Zufällige Klassifikation (Kein Lernen)</p></li></ul><p dir="auto">Ein gutes Modell liegt deutlich über der Diagonalen</p><h2 dir="auto">AUC-Wert (Area Under the Curve)</h2><p dir="auto">Der Auc-Wert misst die Fläche unter der ROC-Kurve</p><ul dir="auto" bullet="*"><li dir="auto"><p dir="auto">AUC=0.5 Zufall</p></li><li dir="auto"><p dir="auto">AUC&gt; 0,6 Modell lernt ein Signal</p></li><li dir="auto"><p dir="auto">AUC = 0.67 Schwaches, aber reales Lernbarhalten</p></li></ul><p dir="auto">Das Modell lernt statistische Unterschiede zwischen NonDemented und Demented, aber die Trennung ist nicht stark.</p><h1 dir="auto">Was hat das Modell gelernt</h1><p dir="auto">Das Modell hat gelernt, dass Bilder mit höherer mittlerer Intensität und Varianz häufiger NonDemented sind und Demented-Bilder tendenziell homogener und dunkler sind</p><p dir="auto">Die Features erhalten Information, bar nicht genug, um eine sichere medizinische Diagnose zu ermöglichen. Während die ROC-Kurve zeigt, ob das Modell grundsätzlich lernt, zeigt die Konfusion Matrix, wo genau Fehler auftreten.</p><h1 dir="auto">Konfusion Matrix-Detaillierte Fehleranalyse</h1><p dir="auto">X-Achse: Vorhegesagte Klassen und Y-Achse: Tatsächlich Klassen.</p><p dir="auto">Die Konfusion Matrix zeigt, wie gut das Modell einzelne Klassen tatsächlich erkennt. In Unserem Fall ergeben sich folgende Werte</p><p dir="auto"><strong>Bedeutung der Felder</strong></p><ul dir="auto" bullet="*"><li dir="auto"><p dir="auto">True Negative (TN): 75 NonDemented-Bilder wurden korrekt als NonDemented erkannt.</p></li><li dir="auto"><p dir="auto">False positive (FP): 3 NonDemented-Bilder wurden fälschlicherweise als Demented klassifiziert</p></li><li dir="auto"><p dir="auto">False Negative (FN): 19 Demented-Bilder wurden fälschlich als NonDemented erkannt</p></li><li dir="auto"><p dir="auto">True Positive (TP): 1 Demented-Bild wurde korrekt als Demented erkannt.</p></li></ul><h2 dir="auto">Interpretation der Ergebnisse</h2><p dir="auto">Das Modell erkennt NonDemented sehr gut, hat aber große Schwierigkeiten, Demented Korrekt zu erkennen. Es gibt viele False Negative, was medizinisch kritisch ist.</p><h2 dir="auto">Precision, Recall und Support</h2><ul dir="auto" bullet="*"><li dir="auto"><p dir="auto">Precision: Wie zuverlässig ist eine Postive</p></li><li dir="auto"><p dir="auto">Recall (TRP): Wie viele Kranke werden erkannt?</p></li><li dir="auto"><p dir="auto">support: Anzahl der echten Fälle pro Klasse</p></li></ul><p dir="auto">Besonders der Recall für Demented ist niedriger, was zeigt, dass das Modell viele erkrankte Personen übersieht.</p><p dir="auto">Bezogen auf die Prozentwerte bedeutet das für NonDemented liegt Recall bei 95%, dies bedeutet, fast alle gesunden Personen werden korrekt erkannt. Precision liegt bei 75%. Wenn das Modell, NonDemented sagt, ist das meistens richtig.</p><p dir="auto">Für Demented Recall liegt bei 5%, dies bedeutet, die Größe Mehrheit der tatsächlich kranken Personen wird nicht erkannt. Precision liegt bei 25%. Wenn das Modell, Demented vorhersagt, liegt es oft falsch.</p><p dir="auto">Das Modell wurde mit einfachsten statistischen Features (Mean, Varianz, Skewness) trainiert. Diese Merkmale unterscheiden gesunde Bilder gut, sind aber nicht spezifisch genug, um subtile Krankhafte Veränderungen zuverlässig zu erkennen.</p><p dir="auto">Das Modell ist daher stark auf die Mehrheitsklasse (NonDemented) basiert und bevorzugt sichere Vorhersagen für gesund.</p><h1 dir="auto">Zusammenhang zwischen Konfusion Matrix und ROC-Kurve</h1><p dir="auto">Die ROC-Kurve bewertet das Modell über alle möglichen Entscheidungsschwellen hinweg. Sie zeigt, ob das Modell grundsätzlich trennen kann, unabhängig von einer festen Entscheidung. Die Konfusion Matrix hingegen zeigt das Ergebnis für einen konkreten Schwellenwert (Standard: 0.5).</p><p dir="auto">Ein Modell kann eine Brauchbare ROC-AUC haben (z. B. 0.67) aber trotzdem schlechte Konfusion Matrix für eine Klasse zeigen. Das ist hier genau der Fall. Die ROC-Kurve zeigt das Modell lernt etwas (besser als Zufall) und die Konfusion Matrix zeigt die konkrete Entscheidung benachteiligt Demented stark.</p><h1 dir="auto">Neurales Netz</h1><p dir="auto">Obwohl bereits ein Ergebnis mit logistischer Regression vorlag, wurde zusätzlich ein neuronales Netz eingesetzt, um zu prüfen, on nichtlineare Zusammenhänge zwischen Features besser erfasst werden können.</p><p dir="auto">Die logistische Regression ist ein lineares Modell. Sie kann nur lineare Trennungen im Feature-Raum lernen.</p><p dir="auto">Ein einfaches neurales Netz wurde als Bonus implementiert.</p><p dir="auto">ROC-Auc bei Regression liegt bei 0.67 und bei Neurales Netz bei 0.72. Ein neurales Netz kombiniert Features nichtlinear, Kann komplexere Entscheidungsgrenzen modellieren, ist flexibler bei überlappenden Klassen.</p><p dir="auto">NN wurde nicht gefordert, NN ist weniger interpretierbar, es gibt auch höheres Overfitting-Risiko.</p><p dir="auto">Es dient nur zur Bestätigung, dass mehr Modell-Komplexität etwas hilft-aber keine Wunder bewirkt.</p>
ASPEKT | Logistische Regression | Neurales Netz
-- | -- | --
Modelltyp | Linear | Nichtlinear
Interpretierbarkeit | Hoch | Geringer
Komplexität | Niedrig | Höher
ROC-AUC | ca. 0.67 | ca. 0.72
Lernfähigkeit | Begrenzt | Höher

<p dir="auto">Das neurale Netz erzielt eine höhere ROC-AUC, was zeigt, dass es die Klassen etwas besser trennen kann. Der Zugewinn ist jedoch moderat, da auch hier einfache statistische Features verwendet werden.</p><p dir="auto">Beide Modelle lernen keine medizinischen Strukturen, sondern ausschließlich statistische Unterschiede in den Pixelwerten.</p><p dir="auto">Das neuronale netzt bestätigt. Die Information in den gewählten Features ist begrenzt. Verbesserungen erfordern reichere Merkmale.</p><h1 dir="auto">Gesamtfazit (Modell &amp; Daten)</h1><h3 dir="auto">was hat funktioniert</h3><p dir="auto">Die Datenvorverarbeitung hat gut funktioniert, die Bilder waren korrekt normalisiert, vollständig geladen und es gab keine fehlenden Werte. Weiterhin war die Klassenverteilung vollständig balanciert, was eine faire Modellbewertung ermöglich hat. Was die Feature-Extraktion (Mean Intensity, Varianz, Skwness) betreffen, lieferten sie numerische Merkmale, die sich für klassische Modelle und neuronale Netze eignen. Außerdem war die Regression einfach zu interpretieren und eignet sich gut las Baselinemodell.</p><h3 dir="auto">was hat nicht funktioniert</h3><p dir="auto">Die Merkmale basieren ausschließlich auf globalen Intensitätswerten und Berücksichtigen keine räumlichen Strukturen im Gehirn. Dadurch war die Trennschärfe für die Klasse Demented begrenzt, was sich in einem niedrigen Recall gezeigt hat. Darüber hinaus zeigte beim neuronalen Netz sich Overfitting, die Trainingsgenauigkeit stieg weiter an, während sich die Validierungsgenauigkeit nur leicht verbesserte</p><h3 dir="auto">Welche Aussagekraft haben die Daten</h3><p dir="auto">Die statistischen Analysen Histogramme, Korrelation zeigen, dass er erkennbare Unterschiede zwischen gesunden und erkrankten Bildern gibt, diese jedoch nicht stark genug sind, um eine hochpräzise Klassifikation allein zu ermöglichen. Die Daten sind dann geeignet für explorative Analyse und Baseline-Modelle sogar Vergleich verschiedener Modellansätze</p><p dir="auto">Die Daten erhalten begrenzte, aber reale Information. für eine zuverlässige Diagnose wären nötig, zusätzliche Features, räumliche Bildinformationen, eventuell CNNs.</p><!--EndFragment-->
</body>
</html># Ziel der Vierten Phasen war zu überprüfen

Ob die vorher extrahierten einfachen statistischen Merkmale nämlich Mean_Intensity, Variance_Intensity und Skewness_Intensity aus MRT-Bildern ausreichen, um zwischen NonDemented(gesund) und Demented(erkrankt) zu unterscheiden. Dabei sollte kein komplexes Modell, sondern bewusst ein einfaches, gut interpretierbares Modell verwendet werden.

Die ursprünglichen Klassen (NonDemented, VeryMildDemented, MidDemented, ModerateDemented) wurden zu einer binären Zielvariable zusammengefasst: NonDemented = 0, Alle Demented-Klassen = 1

Diese Transformation war notwendig, in einer binären Klassifikation durchführen zu können, wie sie für ROC-Analysen üblich ist.

# Aber stellt sich die Frage, warum logische Regression?

Die logische Regression wurde gewählt, weil

* sie einfach ist,
* sie Wahrscheinlichkeiten ausgibt,
* sie gut interpretierbar ist,
* sie sich besonders gut für binäre Klassifikationsprobleme eignet

# ROC-Kurve

## Was zeigt die Roc-Kurve

Die ROC-Kurve zeigt, wie gut das Modell zwischen den beiden Klassen unterscheiden kann, unabhängig von einem festen Schwellenwert-

* X-Achse (False Postive Rate -FPR)

Anteil gesunder Personen, die fälschlicherweise als Krank klassifiziert werden.

* Y-Achse (True Positive Rate-TPR/Recall)

Anteil tatsächlich erkrankter Personen, die korrekt erkrankt werden.

## Bedeutung der Linien

* Blaue Linie: Leistung des Modells bei verschiedenen Schwellenwerten
* Gestrichelte Diagonale: Zufällige Klassifikation (Kein Lernen)

Ein gutes Modell liegt deutlich über der Diagonalen

## AUC-Wert (Area Under the Curve)

Der Auc-Wert misst die Fläche unter der ROC-Kurve

* AUC=0.5 Zufall
* AUC\> 0,6 Modell lernt ein Signal
* AUC = 0.67 Schwaches, aber reales Lernbarhalten

Das Modell lernt statistische Unterschiede zwischen NonDemented und Demented, aber die Trennung ist nicht stark.

# Was hat das Modell gelernt

Das Modell hat gelernt, dass Bilder mit höherer mittlerer Intensität und Varianz häufiger NonDemented sind und Demented-Bilder tendenziell homogener und dunkler sind

Die Features erhalten Information, bar nicht genug, um eine sichere medizinische Diagnose zu ermöglichen. Während die ROC-Kurve zeigt, ob das Modell grundsätzlich lernt, zeigt die Konfusion Matrix, wo genau Fehler auftreten.

# Konfusion Matrix-Detaillierte Fehleranalyse

X-Achse: Vorhegesagte Klassen und Y-Achse: Tatsächlich Klassen.

Die Konfusion Matrix zeigt, wie gut das Modell einzelne Klassen tatsächlich erkennt. In Unserem Fall ergeben sich folgende Werte

**Bedeutung der Felder**

* True Negative (TN): 75 NonDemented-Bilder wurden korrekt als NonDemented erkannt.
* False positive (FP): 3 NonDemented-Bilder wurden fälschlicherweise als Demented klassifiziert
* False Negative (FN): 19 Demented-Bilder wurden fälschlich als NonDemented erkannt
* True Positive (TP): 1 Demented-Bild wurde korrekt als Demented erkannt.

## Interpretation der Ergebnisse

Das Modell erkennt NonDemented sehr gut, hat aber große Schwierigkeiten, Demented Korrekt zu erkennen. Es gibt viele False Negative, was medizinisch kritisch ist.

## Precision, Recall und Support

* Precision: Wie zuverlässig ist eine Postive
* Recall (TRP): Wie viele Kranke werden erkannt?
* support: Anzahl der echten Fälle pro Klasse

Besonders der Recall für Demented ist niedriger, was zeigt, dass das Modell viele erkrankte Personen übersieht.

Bezogen auf die Prozentwerte bedeutet das für NonDemented liegt Recall bei 95%, dies bedeutet, fast alle gesunden Personen werden korrekt erkannt. Precision liegt bei 75%. Wenn das Modell, NonDemented sagt, ist das meistens richtig.

Für Demented Recall liegt bei 5%, dies bedeutet, die Größe Mehrheit der tatsächlich kranken Personen wird nicht erkannt. Precision liegt bei 25%. Wenn das Modell, Demented vorhersagt, liegt es oft falsch.

Das Modell wurde mit einfachsten statistischen Features (Mean, Varianz, Skewness) trainiert. Diese Merkmale unterscheiden gesunde Bilder gut, sind aber nicht spezifisch genug, um subtile Krankhafte Veränderungen zuverlässig zu erkennen.

Das Modell ist daher stark auf die Mehrheitsklasse (NonDemented) basiert und bevorzugt sichere Vorhersagen für gesund.

# Zusammenhang zwischen Konfusion Matrix und ROC-Kurve

Die ROC-Kurve bewertet das Modell über alle möglichen Entscheidungsschwellen hinweg. Sie zeigt, ob das Modell grundsätzlich trennen kann, unabhängig von einer festen Entscheidung. Die Konfusion Matrix hingegen zeigt das Ergebnis für einen konkreten Schwellenwert (Standard: 0.5).

Ein Modell kann eine Brauchbare ROC-AUC haben (z. B. 0.67) aber trotzdem schlechte Konfusion Matrix für eine Klasse zeigen. Das ist hier genau der Fall. Die ROC-Kurve zeigt das Modell lernt etwas (besser als Zufall) und die Konfusion Matrix zeigt die konkrete Entscheidung benachteiligt Demented stark.

# Neurales Netz

Obwohl bereits ein Ergebnis mit logistischer Regression vorlag, wurde zusätzlich ein neuronales Netz eingesetzt, um zu prüfen, on nichtlineare Zusammenhänge zwischen Features besser erfasst werden können.

Die logistische Regression ist ein lineares Modell. Sie kann nur lineare Trennungen im Feature-Raum lernen.

Ein einfaches neurales Netz wurde als Bonus implementiert.

ROC-Auc bei Regression liegt bei 0.67 und bei Neurales Netz bei 0.72. Ein neurales Netz kombiniert Features nichtlinear, Kann komplexere Entscheidungsgrenzen modellieren, ist flexibler bei überlappenden Klassen.

NN wurde nicht gefordert, NN ist weniger interpretierbar, es gibt auch höheres Overfitting-Risiko.

Es dient nur zur Bestätigung, dass mehr Modell-Komplexität etwas hilft-aber keine Wunder bewirkt.

<table>
<tr>
<td>

**ASPEKT**
</td>
<td>

**Logistische Regression**
</td>
<td>

**Neurales Netz**
</td>
</tr>
<tr>
<td>Modelltyp</td>
<td>Linear</td>
<td>Nichtlinear</td>
</tr>
<tr>
<td>Interpretierbarkeit</td>
<td>Hoch</td>
<td>Geringer</td>
</tr>
<tr>
<td>Komplexität</td>
<td>Niedrig</td>
<td>Höher</td>
</tr>
<tr>
<td>ROC-AUC</td>
<td>ca. 0.67</td>
<td>ca. 0.72</td>
</tr>
<tr>
<td>Lernfähigkeit</td>
<td>Begrenzt</td>
<td>Höher</td>
</tr>
</table>

Das neurale Netz erzielt eine höhere ROC-AUC, was zeigt, dass es die Klassen etwas besser trennen kann. Der Zugewinn ist jedoch moderat, da auch hier einfache statistische Features verwendet werden.

Beide Modelle lernen keine medizinischen Strukturen, sondern ausschließlich statistische Unterschiede in den Pixelwerten.

Das neuronale netzt bestätigt. Die Information in den gewählten Features ist begrenzt. Verbesserungen erfordern reichere Merkmale.

# Gesamtfazit (Modell & Daten)

### was hat funktioniert

Die Datenvorverarbeitung hat gut funktioniert, die Bilder waren korrekt normalisiert, vollständig geladen und es gab keine fehlenden Werte. Weiterhin war die Klassenverteilung vollständig balanciert, was eine faire Modellbewertung ermöglich hat. Was die Feature-Extraktion (Mean Intensity, Varianz, Skwness) betreffen, lieferten sie numerische Merkmale, die sich für klassische Modelle und neuronale Netze eignen. Außerdem war die Regression einfach zu interpretieren und eignet sich gut las Baselinemodell.

### was hat nicht funktioniert

Die Merkmale basieren ausschließlich auf globalen Intensitätswerten und Berücksichtigen keine räumlichen Strukturen im Gehirn. Dadurch war die Trennschärfe für die Klasse Demented begrenzt, was sich in einem niedrigen Recall gezeigt hat. Darüber hinaus zeigte beim neuronalen Netz sich Overfitting, die Trainingsgenauigkeit stieg weiter an, während sich die Validierungsgenauigkeit nur leicht verbesserte

### Welche Aussagekraft haben die Daten

Die statistischen Analysen Histogramme, Korrelation zeigen, dass er erkennbare Unterschiede zwischen gesunden und erkrankten Bildern gibt, diese jedoch nicht stark genug sind, um eine hochpräzise Klassifikation allein zu ermöglichen. Die Daten sind dann geeignet für explorative Analyse und Baseline-Modelle sogar Vergleich verschiedener Modellansätze

Die Daten erhalten begrenzte, aber reale Information. für eine zuverlässige Diagnose wären nötig, zusätzliche Features, räumliche Bildinformationen, eventuell CNNs.