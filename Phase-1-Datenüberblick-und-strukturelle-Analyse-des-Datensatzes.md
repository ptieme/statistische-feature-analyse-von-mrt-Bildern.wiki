# 1. Überblick über den Datensatz

In diesem Projekt wird ein vorverarbeiteter Auszug aus dem Alzheimer’s Disease Multiclass Dataset verwendet. Der Datensatz liegt in Form einer serialisierten Pickle-Datei (P7_mri_normalized_data.pkl) vor und enthält bereits normalisierte MRT-Bildaten.

Ziel dieser ersten Projektphasen ist es, ein strukturelles Verständnis der Daten zu erlangen, ohne bereits inhaltliche Interpretationen oder Modellierungen vorzunehmen.

# 2. Struktur des DataFrames

Der geladene DataFrame besteht aus 400 Einträgen (Zeilen) und 3 Spalten. Jede Zeile repräsentiert ein einzelnes MRT-Bild.

# 2.1 Spaltenbeschreibung:

- Image_id Eindeutiger Identifikator des jeweiligen Bildes. Dient ausschließlich der Referenz und Nachvollziehbarkeit.
- Target_Class Klinischer Klassenlabel(Ground Thruth), das den kognitiven Zustand des Patienten beschreibt. Die möglichen Klassen sind:
- NonDemented
- VeryMildDemented
- MildDemented
- ModerateDemented
- Normalized_Image Das MRT-Bild selbst, gespeichert als zweidimensionales NumPy-Array. Die Bilddimension beträgt 190 × 200 Pixel. Die Intensitätswerte sind im Bereich \[0,1\] normalisiert.

# 3. Klassenverteilung

Die Analyse der Klassenverteilung zeigt, dass jede Klasse exakt gleich häufig vertreten ist. Der Datensatz isst somit vollständig balanciert, was eine wichtige Voraussetzung für spätere Klassifikationsverfahren darstellt.

# 4. Erste visuelle Exploration

Zur Validierung der Bilddaten wurde exemplarisch ein einzelnes normalisiertes MRT-Bild visualisiert. Die Darstellung erfolgt in Graustufen, was dem medizinischen Standard für MRT-Bilder entspricht. Zur besseren Verständlichkeit wurden repräsentative MRT-Bilder aller Klassen dargestellt

![bobo.png](uploads/873a020f9b97b5ce32bcd55c25503c7f/bobo.png){width="656" height="173"}

Die Bilder Ziegen zunehmende Ventrikel Vergrößerung und Gewebeveränderungen bei steigender Demenzstufe.

Diese Visualisierung dient ausschließlich der strukturellen Überprüfung der Daten und erlaubt zu diesem Zeitpunkt keine diagnostischen oder statistischen Aussagen.

# 5. Abgrenzung dieser Projektphase

In dieser ersten Phase wurden keine Filterungen, statistischen Auswertungen oder Klassifikationen durchgeführt. Ziel war ausschließlich das Verständnis der Datenstruktur, der Klassenlabels sowie der Bildrepräsentation.

Weiterführende Analysen erfolgen in den folgenden Projektabschnitten.

# 6.Übergang zur Histogramm-Analyse

Nachdem wir die Datenstruktur, die Klassen-Verteilung sowie die Normalisierung überprüft haben, wenden wir uns nun der Analyse der Bildinhalte selbst zu. Ziel ist es zu verstehen, ob sich die MRT-Bilder der verschiedenen Klassen bereits auf Pixelebene unterscheiden.

In allen Klassen zeigt sich eine starke Häufung niedriger Intensitätswerte nahe 0. Dies ist typisch für MRT-Bilder und entspricht dunklen Bildbereichen wie Hintergrund oder Flüssigkeit. Zusätzlich sind Peaks im hohen Intensitätsbereich sichtbar, die helle Gewerbestrukturen repräsentieren