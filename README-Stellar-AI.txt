# Stellarscope + Stellar AI

## Ce qui a été intégré
- Widget Stellar AI directement dans le site existant.
- Interface responsive, compatible avec le thème clair/sombre du site.
- Conversation, questions rapides, effacement et nouvelle discussion.
- Contexte du site transmis au serveur (séances disponibles et langue).
- Mode local de démonstration lorsque aucun serveur IA n'est configuré.
- Aucun secret/API key n'est exposé dans le navigateur.

## Activer un véritable modèle d'IA
Le fichier HTML est prêt à appeler un endpoint serveur. Dans le code, avant le script Stellar AI, configurez :

```html
<script>
window.STELLAR_AI_CONFIG = {
  endpoint: "/api/stellar-ai",
  requestTimeout: 25000
};
</script>
```

L'endpoint doit accepter une requête `POST` JSON de cette forme :

```json
{
  "message": "Explique-moi Saturne",
  "history": [
    {"role": "user", "content": "Bonjour"},
    {"role": "assistant", "content": "Bonjour !"}
  ],
  "context": {
    "site": "Stellarscope",
    "language": "fr",
    "visitor": {"name": "…", "connected": true},
    "sessions": []
  }
}
```

Et retourner :

```json
{"reply": "Saturne est une planète géante gazeuse…"}
```

**Important :** le backend doit appeler le fournisseur IA avec une clé conservée uniquement dans une variable d'environnement serveur. Ne mettez jamais de clé API dans le HTML ou dans JavaScript côté navigateur. Ajoutez aussi une limite de taille, un contrôle de débit et une validation des entrées.

## Lancement
Ouvrez le fichier HTML dans un navigateur pour tester l'interface locale. Pour activer les réponses IA réelles, hébergez le site avec le backend `/api/stellar-ai` décrit ci-dessus. Les comptes et réservations déjà présents dans le fichier d'origine conservent leur fonctionnement côté navigateur ; ils ne deviennent pas des comptes sécurisés côté serveur par cette intégration.
