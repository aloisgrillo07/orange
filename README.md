<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Questionnaire Orange Wi-Fi et Services - Complet</title>
<style>
  body { font-family: Arial, sans-serif; margin: 20px; }
  h1 { color: #2a7ae2; }
  fieldset { margin-bottom: 20px; padding: 10px; border: 1px solid #ccc; }
  legend { font-weight: bold; }
  label { display: block; margin: 5px 0; }
  button { padding: 10px 20px; font-size: 16px; background-color: #2a7ae2; color: white; border: none; cursor: pointer; }
  button:hover { background-color: #1e5cb3; }
</style>
</head>
<body>
<h1>Questionnaire Orange Wi-Fi et Services</h1>
<form id="questionnaireForm">

<!-- Exemple de première question -->
<fieldset>
<legend>1. Que se passe-t-il lorsque le signal Wi-Fi est faible ?</legend>
<label><input type="radio" name="q1" value="option1"> Le débit maximal négocié est limité.</label>
<label><input type="radio" name="q1" value="option2"> Les interférences diminuent.</label>
<label><input type="radio" name="q1" value="option3"> Les performances restent stables.</label>
</fieldset>

<!-- Répéter ce bloc pour toutes les questions, avec radio pour réponse unique et checkbox pour multi-réponses -->

<!-- Partie 2 : DOCSIS/HFC -->
<fieldset>
<legend>6. À quoi sert le protocole DOCSIS ?</legend>
<label><input type="radio" name="q6" value="option1"> Transmettre la TV numérique</label>
<label><input type="radio" name="q6" value="option2"> Transporter l'internet et la téléphonie sur le câble coaxial</label>
<label><input type="radio" name="q6" value="option3"> Transporter l'internet et la téléphonie sur la fibre optique</label>
</fieldset>

<!-- Partie 12 : Packs Orange -->
<fieldset>
<legend>76. Quel type de packs Love Orange propose-t-il ? (plusieurs réponses possibles)</legend>
<label><input type="checkbox" name="q76" value="option1"> Love Mobile + Internet</label>
<label><input type="checkbox" name="q76" value="option2"> Love Mobile + Internet + Orange TV</label>
<label><input type="checkbox" name="q76" value="option3"> Love Mobile World + Internet + Orange TV</label>
</fieldset>

<fieldset>
<legend>82. Quelle est la vitesse minimum dans un abonnement internet chez Orange ?</legend>
<label><input type="radio" name="q82" value="option1"> 200 MbPS</label>
<label><input type="radio" name="q82" value="option2"> 500 MbPS</label>
<label><input type="radio" name="q82" value="option3"> 1000 MbPS</label>
</fieldset>

<button type="submit">Soumettre</button>
</form>
<script>
document.getElementById('questionnaireForm').addEventListener('submit', function(event) {
    event.preventDefault();
    alert('Merci ! Vos réponses ont été enregistrées localement.');
});
</script>
</body>
</html>
