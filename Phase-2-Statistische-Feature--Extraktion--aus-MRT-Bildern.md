Nach der explorativen Datenanalyse in Phase 1, in der die Struktur des Datensatzes, die Klassenverteilung sowie das Bildformat untersucht wurden, folgt in Phase 2 die quantitative Beschreibung der MRT-Bilder.

Ziel dieser Phase ist es, die visuelle Information der normalisierten MRT-Bilder in numerische Merkmale zu überführen, um eine statistische Analyse und eine spätere Klassifikation zu ermöglichen.

# 1. Zielsetzung der Phase 2

Die ursprünglichen MRT-Bilder bestehen aus hochdimensionalen Pixelmatrizen (190 × 200). Um diese Daten statisch auswertbar zu machen, wird für jedes normalisierte Bild die Intensitätsverteilung analysiert und durch kompakte statische Merkmale beschrieben.

Konkret werden folgende Schritte durchgeführt:

- Berechnung eines Intensitätshistogramms pro Bild
- Ableitung statistischer Kennzahlen aus der Intensitätsverteilung
- Speicherung dieser Kennzahlen als neue Feauture-Spalten im Datagramm

# 2. Methodisches Vorgehen.

Die Spalte Normalized_Image enthält jedes MRT-Bild als zweidimensionales NumPy-Array. Alle Pixelintensitäten sind bereits auf den Wertebereich \[0,1\] normalisiert, was eine vergleichbare statistische Auswertung aller Bilder ermöglicht.

# 2.1 Intensitätshistogramm- Grundidee

Ein Intensitätshistogramm beschreibt, wie häufig bestimmte Grauwertintensitäten im Bild auftreten. Es stellt somit eine statistische Zusammenfassung der Bildinformation dar.

Für jedes Bild wird:

* das Bild in einen eindimensionalen Pixelvektor umgewandelt
* der Wertbereich \[0,1\] in 256 Intervalle (Bins) unterteilt
* die Anzahl der Pixel pro Intervall berechnet

Die Histogramm Berechnung erfolgt für alle Bilder des Datensatzes, während die Visualisierung exemplarisch an einem einzelnen Bild gezeigt wird.

# 2.1 Wahl der Zielvariable (Target_Class)

Die Spalte Target_Class enthält die medizinische Klassifikation der jeweiligen MRT-Aufnahme:

* NonDemented
* VeryMildDemented
* MildDemented
* ModerateDemented

Diese Variable stellt die Ground-Truth-Information dar und ist essenziell, um die extrahierten statistischen Merkmale später medizinisch interpretieren zu können. Andere Spalten wie Image_ID besitzen keine inhaltliche Bedeutung für die Analyse.

# 3 Extrahierte statistische Merkmale

Aus der Intensitätsverteilung jedes Bildes werden folgende Merkmale berechnet:

* Mittelwert der Intensität

  beschreibt die durchschnittliche Helligkeit des Bildes
* Varianz der Intensität

  misst die Streuung der Intensitätswerte und kann als Indikator für Gewebeheterogenität interpretiert werden
* Schiefe(Skewness)

  beschreibt die Asymmetrie der Intensitätsverteilung

Diese Merkmale stellen eine Kompakte, numerische Repräsentation des jeweiligen Intensitätshistogramms dar.

# 3.1 Positive Beobachtungen bis zu diesem Punkt

* Die Bilddaten sind vollständig normalisiert und konsistent strukturiert
* Die Histogramm-basierten Features lassen sich stabil für alle Bilder berechnen
* Die Feature-Extraktion reduziert die Datenkomplexität erheblich
* Die resultierenden Feautures sind interpretierbar und statistisch sinnvoll.

  ```
                          Analyse des Intensitätshistogramm:
  ```

Das Intensitätshistogramm zeigt eine starke Konzentration von Pixeln bei niedrigen Intensitätswerten um 0,05-0,1, was Hauptsächlichen dem Hintergrund und sehr dunklen Bildbereichen entspricht. Ein weiterer ausgeprägter Peak bei hohen Intensitäten um 0,85-0,95 weist auf helle Gewebestrukturen hin. Die ungleichmäßige Verteilung der Intensitäten bestätigt, dass statistische Kenngrößen wie Mittelwert, Varianz und Schiefe geeignet sind, um strukturelle Unterschiede im MRT-Bild quantitativ zu erfassen.

