# 1. Umwandlung der Zielvariable in eine binäre Form (Target_Binary)

Zu Beginn dieser Analyse wurde die Zielvariable Target_Class, die ursprünglich mehrere Klassen enthält (NonDemented, VeryMildDemented, MildDemented, ModerateDemented), in eine binäre Variable umgewandelt.

Dabei gilt 0 = NonDemented, 1 = Demented (alle Formen von Demented zusammengefasst). So, die neue Variable heißt Target_Binary.

Nachdem die Zielvariable vorbereitet wurde, kann nun untersucht werden, wie stark die extrahierten Bildmerkmale mit dem Zielwert zusammenhängen.

# 2. Korrelationsmatrix (Feature vs. Zielwert)

### 2.1 Was macht eine Korrelationmatrix

Die Korrelationsmatrix zeigt den linearen Zusammenhang zwischen mehreren numerischen Variablen. In diesem Projekt wurden folgende Features verwendet:

* Mean_intensity: mittlere Pixelintensität eines Bildes
* Variance_Intensity: Streuung der Pixelintensitäten
* Skewness_Intensity: Schiefe der Intensitätsverteilung
* Target_Binary: Zielwert (0 oder 1)

Man kann auch feststellen, dass jede Zahl in der Matrix zwischen –1 und +1 liegt.

+1 bedeutet starke positive Korrelation, bei 0 gibt es keinen Zusammenhang, und –1 bedeutet starke negative Korrelation.

### 2.2 Interpretation der einzelnen Werte

Auf dem Bild hat man mehrere Features. Mean_intensity vs. Target_Binary ungefähr –0,14. Es ist sehr schwach, negativer Zusammenhang. Die mittlere Intensität unterscheidet Demented und NonDemented kaum.

Variance_Intensity vs. Target_Binary ungefähr –0,14. Es ist ebenfalls eine sehr schwache Korrelation. Die Streuung der Pixelwerte ist kein guter Trennfaktor.

Skewness_Intensity vs. Target_Binary ungefähr +0,31. Es ist schwach, aber positiver Zusammenhang. Die Form der Intensitätsverteilung enthält mehr Information über den Zielwert.

Kein Feature zeigt eine starke Korrelation mit dem Zielwert. Das deutet darauf hin, dass einfache Intensitätsmerkmale allein nicht ausreichen, um Demenz zuverlässig zu erkennen.



Um diese numerischen Ergebnisse besser zu verstehen, werden die Bildverteilungen nun visuell analysiert.

# 3. Histogramm-Analyse: NonDemented vs. ModerateDemented

### 3.1 Aufbau der Histogramme

Für jede Klasse wurden Histogramme der normalisierten Pixelintensitäten erstellt.

X-Achse: Pixelintensität (0 = Schwarz, 1= Weiß)

y-Achse: Anzahl der Pixel

jedes Histogramm basiert auf allen Pixeln aller Bilder einer Klasse



Jetzt versuchen wir uns NonDemented anzuschauen. Zwei Peaks sind zu sehen. Man sieht einen Peak nahe 0,0. Es kann gesagt werden, dass es viele dunkle Pixel gibt. Ein weiterer Peak nahe 1,0. Es kann gesagt werden, dass es viele helle Pixel gibt. Außerdem hat man einen Mittelwert von 0,096 und eine Varianz von 0,124. Zum Schluss kann man sagen, dass NonDemented-Bilder mehr Kontrast und eine größere Streuung der Intensitäten besitzen.

Was ModeratedDemented betrifft, sieht man einen dominanten Peak nahe 0,0. Kaum Pixel mit hoher Intensität sind zu sehen. Zum Schluss kann gesagt werden, dass ModerateDemented-Bilder insgesamt dunkler und homogener sind.

### 3.3 Bedeutung von Mean und Varianz

Mittelwert bedeutet in dem Kontext die durchschnittliche Helligkeit des Bildes und darüber hinaus zeigt die Varianz, wie stark sich die Pixelwerte unterscheiden.

Wichtig hier ist zu merken: Ein höherer Mean bedeutet ein helleres Bild und eine höhere Varianz bedeutet mehr Struktur und Kontrast.

Nun ist es entscheidend zu sehen, ob diese Unterschiede ausreichen, um die Klassen zu trennen.

# 4. Scatterplot: Mean Intensity vs. Variance Intensity

### 4.1 Ziel des Scatterplots

Mit Scatterplots kann man Features wie Mean_intensity und Variance_Intensity bezogen auf das Projekt visualisieren.

Nicht wundern! Jeder Punkt entspricht einem Bild.



Es besteht ein klarer positiver Zusammenhang zwischen Mean und Varianz. Hellere Bilder haben auch mehr Streuung.

Die Klassen überlappen stark und man hat keine klare Trennlinie zwischen NonDemented VeryMid/Mild und ModerateDemented.

Zum Schluss lässt sich sagen: Obwohl Unterschiede existieren, sind sie nicht stark genug, um diese Klassen visuell oder statistisch sauber zu trennen.

# REVIEW

##### Was ist Schief gelaufen?

Die verwendeten Features (Mean, Varianz, Skewness) sind zu global. Lokale Bildinformation fehlt, starke Überlappung der Klassen im Feauture-Raum.

##### Warum wurden die Daten so bearbeitet?

Die MRT-Bilder wurden normalisiert, damit alle Pixelintensitäten im Bereich von 0 bis 1 liegen. Zusätzlich wurde die Zielvariable in eine binäre Variable (NonDemented vs. Demented) umgewandelt. Dadurch werden statistische Vergleiche zwischen Bildmerkmalen und der Zielklasse ermöglicht.

##### Was hat funktioniert?

Ein erster Unterschied zwischen den Klassen ist in Histogrammen sichtbar. Insbesondere die Skewness (Schiefe) zeigt einen gewissen Zusammenhang mit der Zielvariable. Außerdem zeigen die Histogramme, dass sich Helligkeitsverteilungen zwischen NonDemented und ModerateDemented unterscheiden.

##### Was hat nicht funktioniert?

Die Korrelationen zwischen Mean_Intensity, Variance_Intensity und der Zielvariable sind schwach.

Es gibt keine klare Trennung der Klassen anhand dieser beiden Merkmale. Auch im Scatterplot überlappen sich die Klassen stark, sodass keine eindeutigen Entscheidungsgrenzen erkennbar sind.

##### Welche Aussagekraft haben die Daten?

Es lässt sich sagen, dass die verwendeten statistischen Merkmale (Mean_Intensity, Variance_Intensity und Skewness) nur eine begrenzte Aussagekraft für die Klassifikation von Demented vs. NonDemented besitzen. Die Merkmale eignen sich eher für eine explorative Analyse, reichen jedoch allein nicht für eine zuverlässige Klassifikation aus.