<html><head></head><body><h1>Tableau des erreurs AlertBadge</h1>

Badge | Type d'erreur | Message utilisateur | Action requise
-- | -- | -- | --
🟢 Valide | Aucune | Révision synchronisée | Aucune
⚠️ Avertissement | District enregistré - addressID manquant | Révision courante non synchronisée avec la base - addressID manquant - Consulter le rapport de validation | Consulter rapport validation
⚠️ Avertissement | District enregistré - districtID manquant | Révision courante non synchronisée avec la base - districtID manquant - Consulter le rapport de validation | Consulter rapport validation
⚠️ Avertissement | District enregistré - mainTopoID manquant | Révision courante non synchronisée avec la base - mainTopoID manquant - Consulter le rapport de validation | Consulter rapport validation
⚠️ Avertissement | District enregistré - IDs manquants | Révision courante non synchronisée avec la base - IDs manquant - Consulter le rapport de validation | Consulter rapport validation
⚠️ Avertissement / bientôt erreur | Seuil suppression dépassé | Seuil de suppression dépassé<br/><br/>Dépassé:<br/>Adresses: [%] ([nombre]/[total])<br/>Toponymes: [%] ([nombre]/[total]) | Ajuster stratégie suppression
🔴 Erreur | Job échoué - Date manquante | Révision courante non synchronisée avec la base - Date mise à jour manquante | Vérifier config champs obligatoires
🔴 Erreur | Job échoué - Erreur générale | Révision courante non synchronisée avec la base - Erreur interne contacter le support | Contacter support
🔴 Erreur | Droits insuffisants avec détails | Révision courante non synchronisée avec la base - Droits manquants, [détails] | Vérifier la bal utilisation d'un id ban d'une autre commune
🔴 Erreur | IDs déjà utilisés | Révision courante non synchronisée avec la base - Opération non autorisée<br/><br/>Identifiants déjà utilisés dans la base:<br/><br/>Adresses:<br/>• [IDs]<br/><br/>Toponymes:<br/>• [IDs] | Modifier IDs en conflit
🔴 Erreur | Seuil suppression dépassé | Seuil de suppression dépassé<br/><br/>Dépassé:<br/>Adresses: [%] ([nombre]/[total])<br/>Toponymes: [%] ([nombre]/[total]) | Vérifier la bal
🔴 Erreur | Nouvel enregistrement - addressID manquant | Enregistrement de la BAL sans les identifiants - addressID manquant - Consulter le rapport de validation | Consulter rapport validation
🔴 Erreur | Nouvel enregistrement - districtID manquant | Enregistrement de la BAL sans les identifiants - districtID manquant - Consulter le rapport de validation | Consulter rapport validation
🔴 Erreur | Nouvel enregistrement - mainTopoID manquant | Enregistrement de la BAL sans les identifiants - mainTopoID manquant - Consulter le rapport de validation | Consulter rapport validation
🔴 Erreur | Nouvel enregistrement - IDs manquants | Enregistrement de la BAL sans les identifiants - IDs manquant - Consulter le rapport de validation | Consulter rapport validation
🔴 Erreur | Nouvel enregistrement - Général | Enregistrement de la BAL sans les identifiants - Consulter le rapport de validation | Consulter rapport validation
🔴 Erreur | Erreur système (API/timeout) | Révision courante non synchronisée avec la base - Erreur interne contactez le support | Contacter support
🔴 Erreur | Révision intermédiaire | Révision non validée | BAL intermédiaire bloquée avant la mise en place du système - pas d'info sur le blocage 

</body></html>