# Confusion Matrix des neuronalen Netzes

Die Konfusion Matrix zeigt, wie schön das neurale Netz die Klassen NonDemented und Demented unterscheidet. Die Achsen sind wie folgt definiert: x-Achse (Predicted Label): Vorhergesagte Klasse durch das Modell und Y-Achse (True Label): Tatsächlich Klasse (Ground Truth).

Was haben wir denn. **True Negative (59**). Gesunde Personen wurden korrekt als NonDemented erkannt.

**False Positives** (1). Eine gesunde Person wurde fälschlich als Demented klassifiziert. **False Negatives (17)** Viele tatsächlich demente Personen wurden nicht erkannt. **True positives** (3). Nur Wenige demente Personen wurden korrekt erkannt.

Es lässt sich sagen. Das neuronale Netz erkennt gesunde Personen sehr gut, hat aber große Schwierigkeiten Demented-Fälle korrekt zu identifizieren.