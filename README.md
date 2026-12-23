# TP-SDL
Depôt etude de cas SDL 


TODO : 
    1. Ouvrir EtudeDeCas.rdp, sélectionner systeme_cellule_prod, lancer Check puis Simulate (mode SDL Simulator) pour exécuter le scénario nominal et le scénario concurrent
    (injecter sNouvPiece(1), sCapteurDepotOk, sCapteurPieceArrivee, etc.) et enregistrer les captures d'écran MSC de trace + diagrammes pour l'Étape 1.


    2. Ouvrir Etape2/EtudeDeCas_Etape2.rdp, lancer Check + Simulate, puis tester :

	• un timeout tRetraitMach (20 s sans envoyer sCapteurPieceArrivee) → vérifier sAlerteDefaillance et l'état Defaillance,

	• un timeout tUsinage1 (300 s, déclenchable depuis la vue des timers du simulateur) → vérifier sAlertePanneMachine(1) puis injecter sNouvPiece(2) pour montrer que M2
	continue de fonctionner.

    
    3. Exporter les graphiques SDL/MSC en PNG/PDF pour le rapport.
