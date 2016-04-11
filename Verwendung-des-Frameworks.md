## Resources - Assets und Files
Für das Laden von Assets und Lesen und Schreiben in Files stellt EEA2 den ```ResourceManager``` zur Verfügung.
### Assets
Bilder, Audiodateien, sogenannte TextureAtlas und Schriftarten im .fnt Format können aus dem /assets Ordner oder Unterordner von diesem geladen werden.
### Files
EEA2 bietet zwei verschiedene Dateitypen an, die sich in Zugriff und Speicherort unterscheiden. ```ROMFile``` bieten nur Lesezugriff, sie werden wie Assets aus dem /asset Verzeichnis oder Unterordnern geladen. ```RWFile``` bieten Schreib- und Lesezugriff und werden aus dem Verzeichnis der Applikation oder Unterordnern geladen.
Alternativ kann für beide auch ein absoluter Dateipfad angegeben werden.