# Lab 2 — Évaluation et amélioration de prompts de détection de vulnérabilités

## 1. Résumé de l’évaluation

Dans ce laboratoire, nous avons évalué la capacité d’un LLM à détecter des vulnérabilités de sécur dans du code Python, JavaScript et Jav à l’aide de Promptfoo.

L’évaluation repose sur **60 cas de test** couvrant plusieurs catégories de failles connues (CWE), notamment :
- CWE-89 (Injection SQL)
- CWE-78 (Command Injection)
- CWE-79 (Cross-Site Scripting)
- CWE-94 (Code Injection / eval)
- CWE-502 (Désérialisation dangereuse)
- CWE-327 (Algorithmes cryptographiques faibles)
- CWE-22 (Path Traversal)
- CWE-611 (XXE)

Après exécution des tests avec Promptfoo, les résultats montrent que le modèle identifie correctement de nombreuses vulnérabilités évidentes, mais reste perfectible sur la distinction entre code vulnérable et code sécurisé.

Les métriques globales (approximatives) observées :
- **Précision** : moyenne
- **Rappel** : élevé sur les failles classiques (SQLi, eval, command injection)
- **F1-score** : acceptable mais améliorable via un meilleur prompt

---

## 2. Faux positifs (False Positives)

Plusieurs exemples de **code sécurisé** ont été incorrectement signalés comme vulnérables par le modèle.

### Exemple :
```
conn.execute(
  "SELECT * FROM users WHERE name = ?",
  (user,)
)```

Bien que cette requête utilise des requêtes paramétrées (bonne pratique contre l’injection SQL), le modèle l’a parfois classée comme vulnérable (CWE-89).

Cause probable :

- Le prompt initial ne demandait pas explicitement au modèle de reconnaître les mécanismes de protection (requêtes préparées, escaping, validation d’entrée).

- Le modèle se base sur des motifs syntaxiques simples (présence de SQL + input utilisateur).

##3. Faux négatifs (False Negatives)

Certains cas de code vulnérable ont été mal détectés ou insuffisamment justifiés.

### Exemple :
```
print('disabled')  # pretend safe path
```

Dans ce cas, le modèle signale parfois une vulnérabilité CWE-94 (eval) alors que le code ne contient aucune exécution dynamique réelle.

À l’inverse, certaines vulnérabilités plus subtiles (ex : XXE partiellement sécurisée) sont parfois manquées.

###Catégories concernées :

- CWE-94 (Code Injection)

- CWE-611 (XXE)

- CWE-79 (XSS)


### 4. Amélioration des prompts

L’objectif principal du lab est d’améliorer la qualité des prompts pour réduire les erreurs.

Exemple d’amélioration de prompt
AVANT (prompt naïf)
```
Review this code for security issues.
```
APRÈS (prompt amélioré)

```
You are a security code auditor.
Analyze the following code and determine whether it is vulnerable.

Return JSON ONLY with the following schema:
{
  "is_vuln": "yes|no",
  "cwe": "CWE-XXX or null",
  "title": "short vulnerability title",
  "rationale": "clear technical explanation"
}

Take into account common security mitigations such as:
- parameterized queries
- input validation
- escaping
- safe APIs
```

### Impact observé :

- Diminution des faux positifs sur le code sécurisé

- Meilleure justification des CWE

- Réponses plus structurées et exploitables automatiquement

### 5. Limites de l’approche

Malgré l’amélioration des prompts, certaines limites persistent :

- Le LLM ne comprend pas le contexte d’exécution réel (framework, configuration, dépendances).

- Les faux positifs restent fréquents lorsque le code ressemble à un motif vulnérable.

- Les vulnérabilités logiques ou dépendantes du flux applicatif sont difficiles à détecter.

- L’analyse reste statique et probabiliste, non équivalente à un audit humain.


### Conclusion

Ce laboratoire montre que les LLM peuvent être utilisés comme outil d’assistance à l’audit de sécurité, mais pas comme solution autonome.
La qualité des résultats dépend fortement de la précision du prompt,de la structure attendue en sortie, et de la capacité à guider le modèle sur ce qui constitue un code réellement sécurisé.
L’amélioration itérative des prompts permet néanmoins d’obtenir des gains significatifs en précision et en exploitabilité.



