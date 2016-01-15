# Zāl
## Django-Components

- Modul für hierarchische Datenstruktur
    django-mptt erweitern
    - mptt queries vollständig / related sind bisher nicht verfügbar im standard paket

- Modul für Bearbeitung von Hierarchien im Admin
    feincms.TreeEditor ?

- form widgets (autocomplete, edit mode)
    ajax change forms 
    - django-fragmented-forms ## simurgh-libs
      oder django-angularjs
      oder django-react
    - display
    - 1:n & n:n

    Ziele:
    - change form (übersichtliche anzeige des begriffes und seines kontextes (ast) im admin)


- Arbeitsmappen-Funktionalität
    django-admin-workingfolder


- medienverwaltung / asset management
    - django-asset-repository

    Ziele:
    - protected downloads
    - batch upload
    - bild video audio dokumente
    - verwaltung mehrere "Ansichten" pro Originaldokumente
    - automatische generierung von Ausgabeversionen (Größe, Ausschnitt, Auflösung), iiif API (http://iiif.io/)

- Allgemeines Datenmodel: Entry/DependentEntry-Struktur
    - django-enterprise-models

- Access Management:
    - sowohl auf Entity- und Attribute- als auch auf asset ebene,
      d.h. row- und field-level
    - privat / draft / intern / öffentlich


- Komplexe Suchabfragen
    - basierend auf django-filter
    - verschachtelte suchen


- Komplexe Suchabfragen, Integration in Django-admin
    - django-admin-complexsearch
    - suchen speicherbar machen, quasi dynamische Arbeitsmappen 


- Batch/Multi Edit Funktionalität:
    - admin action "multi edit"
      datensätze auswählen > multi edit mode auswählen > action auswählen > ausführen
