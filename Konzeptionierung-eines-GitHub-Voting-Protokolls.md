
### Rollen:

**Community-Member:** Ein Mitglied der Community, welches das Projekt (Repository) aktiv verfolgt und sich dafür interessiert, dass das Projekt weiterentwickelt wird.

**Repo-Admin:** Ein Community-Member (Owner, Admin, etc.) mit höheren Rechten bei der Repository-Verwaltung.

**Developer:** Ein Community-Mitglied oder Entwickler, welcher eine Pull Request zu einem offenen Issue erstellt und damit eine Lösung anbietet.



## Phase 1: Ausschreibung (Bounty-Funding)

* Ein GitHub-Account erstellt ein Issue zu einem Problem oder einem neuen Feature
* Wenn der Owner bzw. ein autorisierter Benutzer des Open-Source Repositories das Issue als sinnvoll erachtet, kann dieser einen Bounty-Prozess für das Issue einleiten 
* Die Community kann daraufhin das Bounty mit ihrem eigenen **ETH** unterstützen (funden), um einen Developer dazu zu motivieren, das Problem für die gesammelte Bounty zu lösen. Diese kann ein Developer **potentiell** erhalten, wenn er das Issue in einer Pull-Request löst und die Community diese akzeptiert
* Das **ETH**, welches in das Bounty eingezahlt wurde, ist für bestimmten Zeitraum in einem smart contract festgehalten, damit das Bounty nicht kurzfristig negativ manipuliert werden kann
* Findet sich kein Developer, der dieses Issue lösen möchte, erhalten die Community-Mitglieder ihren Bounty-Anteil nach Ablauf des zuvor beschriebenen Zeitraumes zurück


## Phase 2: Issue-Claiming und -Lösung

* Während die Community mit der Bounty eine Art Crowdfunding betreibt, können Developer während der komplette Zeit entscheiden, ob Ihnen das Bounty für das Lösen des Issues hoch genug ist oder nicht
* Sobald das Bounty für einen Developer hoch genug ist, dass er für diese Summe das Issue lösen würde, kann er das Issue für sich reservieren (claimen). Dabei muss folgendes gegeben sein:

> 1.  Kein anderer Developer hat das Issue bereits reserviert (ein Issue kann nur von einem Developer bearbeitet werden)
> 2.  Der Developer muss, um das Issue zu reservieren eine Art “Sicherheit” (collateral) zahlen, welche er verlieren kann, falls er entweder keine Lösung in einem vorgegebenen Zeitraum einreicht oder diese von der Community abgelehnt wird

* Sobald das Issue von einem Developer reserviert ist, hat er einen gewissen Zeitraum, in dem er eine Lösung programmieren und als Pull-Request bereitstellen muss
* Sollte wie bereits beschrieben der Developer keine Pull-Request einreichen, verliert er seine eingezahlte Sicherheit, diese wird daraufhin wieder mit in das Bounty gelegt und das Issue befindet sich daraufhin wieder in der Claiming-Phase



## Phase 3: Pull-Request-Voting

* Nachdem der Developer seine Lösung bereitgestellt hat, kann die Community mit ihren Knowledge-Token (KT) entweder für oder gegen die Pull-Request staken
* Wenn ein Community-Mitglied entweder für oder gegen die Pull-Request staked, muss er zudem einen Kommentar mit angeben, der in der GitHub-Kommentar-Funktion angezeigt wird. Es ist nicht möglich ohne Kommentar zu staken.
* Der Voting-Prozess läuft über einen bestimmten Zeitraum, sobald dieser abgelaufen ist, können keine weiteren Stakes mehr hinzugefügt werden. 
* Stakes können nicht nachträglich entfernt werden, sobald der Stake an den smart contract gesendet wurde, ist dieser bis zur Auflösung des Votings festgehalten


## Phase 4: Auswertung

### Nachdem das Voting abgelaufen ist, kann es folgende Ergebnisse geben: 

**Pull-Request wurde akzeptiert:**

* Die Community hat mehrheitlich die Pull-Request akzeptiert, der Developer und die Community-Mitglieder, die für die Pull-Request abgestimmt haben, teilen sich die gestakten KTs der Community-Mitglieder, die gegen die Pull-Request gestimmt haben, auf
* Der Developer erhält eine fixen prozentualen Anteil der KTs, die Community-Mitglieder teilen sich den Rest in Abhängigkeit dazu, wie viel Prozent ihr Anteil an der gesamten Anzahl an KTs (für die Pull-Request) ausgemacht hat 
* Der Developer erhält seine Bounty als Belohnung für das Lösen des Issues

**Pull-Request wurde abgelehnt:**
* Die Community hat die Pull-Request abgelehnt, der Prozess der Umverteilung der KTs dreht sich in die andere Richtung. Die Pro-Staker verlieren ihren Anteil an die Contra-Staker
* Der Developer verliert seine Sicherheit und diese wird wie beschrieben der Bounty hinzugefügt
* Das Issue befindet sich daraufhin wieder in der Claiming-Phase


## Visualisierung des Protokolls

![diagramm](https://i.ibb.co/Xxh3BNt/Voting-V3.png)

