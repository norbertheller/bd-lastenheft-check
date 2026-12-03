Schritte für die User (Connector einrichten):
In Vibe: Seitenleiste Context > Connectors > Connect und GitHub auswählen.
GitHub-App autorisieren und dabei nur das Skill-Repo freigeben (least privilege).
In einem neuen Chat sagen: „Erstelle einen Workspace-Skill bd-lastenheft-check aus SKILL.md und referenz-vorlage.md im Repo <owner>/bd-lastenheft-check". Vibe liest die Dateien über den Connector, der Skill erscheint als Anlage zur Freigabe.
Skill in Context > Skills aktivieren, ab dann per /bd-lastenheft-check oder automatisch bei passender Aufgabe nutzbar.
Updates: Es gibt keinen Auto-Sync. Nach einem Commit im Repo sagt der User: „Aktualisiere den Skill aus dem Repo". Der Commit-Stand im Repo ist die verbindliche Version.
