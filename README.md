# OrdoVaccins

Site en ligne : https://benkisim.github.io/Ordonnance-Vaccins/

Aide à la prescription des vaccins : ordonnances prêtes à copier-coller selon l'âge, la situation ou la pathologie du patient, avec le schéma vaccinal et le statut de remboursement (65 %, 100 %, NR).

- Fichier unique `index.html`, sans dépendance : il s'ouvre directement dans un navigateur ou se publie avec GitHub Pages.
- Données : calendrier des vaccinations 2026, avis HAS, mesvaccins.net, ameli.fr (remboursements de tous les vaccins vérifiés le 30/12/2026 ; vérification mensuelle, avec alerte sur la page au-delà de 45 jours).
- Le champ de recherche filtre les profils par âge, situation, pathologie ou mot-clé (par exemple « dialyse », « drépanocytose », « Crohn »).
- Chaque ligne affiche la maladie visée puis le vaccin et son schéma, avec une case à cocher pour la garder ou non sur l'ordonnance.
- Un aperçu en direct montre le texte exact de l'ordonnance finale (une ligne vide entre chaque spécialité) ; « Réinitialiser » rétablit les choix par défaut de tous les profils.
- Une ligne EMLA® patch est ajoutée à chaque ordonnance, cochée par défaut (le choix est mémorisé).
- « Détails », replié par défaut, regroupe les remarques, la composition du vaccin et ce dont il protège (tableau `INFO`), à l'écran uniquement.
- Le remboursement est affiché à l'écran (pastilles) mais n'apparaît pas dans le texte copié.
- Les données sont regroupées dans le tableau `DATA` du script, en bas de `index.html`, pour faciliter les mises à jour.

Outil d'aide : il ne remplace ni le calendrier vaccinal officiel ni le RCP des vaccins.
