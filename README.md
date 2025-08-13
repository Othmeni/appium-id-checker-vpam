# Appium ID Checker VPAM

Ce projet permet :
- De lancer un scénario Appium (Android/iOS)
- De capturer tous les IDs
- De comparer avec la version précédente
- De générer un rapport HTML avec Ajoutés / Supprimés / Modifiés

## Installation
1. Installer Maven et Appium
2. Mettre à jour le chemin de ton APK/APP dans ScenarioRunAndCompare.java
3. Exécuter :
```bash
mvn compile exec:java -Dexec.mainClass="appium.ScenarioRunAndCompare"

