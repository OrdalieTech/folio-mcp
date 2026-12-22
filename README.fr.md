# Folio : les registres d'entreprises pour les agents IA

[English](README.md)

Folio est un serveur MCP hébergé qui consulte les registres publics d'entreprises et indique la source de chaque donnée. Il permet de savoir qui dirige une société, si elle est active ou en procédure collective, quels comptes et quels actes elle a déposés, qui la détient, ou si un nom figure sur une liste de sanctions.

La recherche accepte un nom, un SIREN, un SIRET, un numéro de TVA, un numéro de société britannique, un CIK ou un LEI. La couverture est la plus complète en France (Sirene, RNE, BODACC). Le service est en lecture seule et fonctionne sans compte dans la limite des [quotas d'usage](https://folio.ordalie.com/llms.txt).

```
https://folio.ordalie.com/mcp
```

## Connecter Folio

| Client | Méthode |
| --- | --- |
| Claude | [Folio dans l'annuaire Claude](https://claude.ai/directory/connectors/ordalie-folio) |
| ChatGPT | [Folio dans ChatGPT](https://chatgpt.com/plugins/plugin_asdk_app_6b14ffd47b448191aaff6ed52bbf6eaa) |
| Claude Code | `claude mcp add --transport http folio https://folio.ordalie.com/mcp` |
| Claude Code, avec les skills | `/plugin install ordalie-folio --marketplace OrdalieTech/folio-mcp` |
| Codex CLI | `codex mcp add folio --url https://folio.ordalie.com/mcp` |
| Gemini CLI | `gemini extensions install https://github.com/OrdalieTech/folio-mcp` |
| Cursor, VS Code, Cline et autres | [Guide de connexion](llms-install.md) (en anglais) |

Dans un client qui accepte les connecteurs MCP personnalisés, ajoutez l'adresse ci-dessus en choisissant le transport « Streamable HTTP ».

## Exemples de demandes

- Qui dirige Doctolib aujourd'hui, et depuis quand ?
- Ce fournisseur est-il toujours actif ? A-t-il fait l'objet d'une procédure collective ? *Manutan, Gonesse*
- Compare les trois derniers bilans de Manutan, SIREN 334668852.
- Quelles sont les filiales et les sociétés mères de Tesco PLC, numéro 00445790 ?
- Liste les cabinets d'expertise comptable du Nord d'au moins 20 salariés.
- Le nom Rosneft figure-t-il sur une liste de sanctions ?
- Quel est le prix médian au m² d'un appartement à Nantes ?

## Outils

| Outil | Usage |
| --- | --- |
| `search` | Trouver une société par nom ou identifiant, lister des sociétés françaises par activité (NAF), territoire, effectif, chiffre d'affaires ou procédure collective, chercher un dirigeant, un bien ou un acte |
| `get_entity` | Lire la fiche d'une société : identité, statut, dirigeants, comptes annuels, actes, annonces légales, établissements. Comparer 2 à 10 sociétés |
| `get_graph` | Suivre les sociétés mères, les filiales, les actionnaires déclarés et les dirigeants communs |
| `screen` | Comparer un nom aux listes de sanctions, de gel des avoirs et d'exclusion : France, UE, ONU, États-Unis (OFAC SDN), Royaume-Uni, Suisse, Canada, Banque mondiale |
| `get_market` | Obtenir les ratios financiers d'un secteur par code NAF et les prix de vente immobiliers d'une commune |

## Couverture et limites

- La France dispose du plus grand nombre de données. Dirigeants, comptes ou actes sont disponibles pour certains autres pays, dont le Royaume-Uni. Plusieurs pays ne disposent que des données GLEIF, limitées aux entités titulaires d'un LEI.
- Folio ne délivre pas d'extrait Kbis.
- Les déclarations de bénéficiaires effectifs (RBE) ne sont pas accessibles au public. Une participation ou un mandat ne suffit pas à identifier un bénéficiaire effectif.
- L'absence de résultat sur les listes de sanctions ne vaut pas autorisation. Chaque correspondance doit être confirmée auprès de l'éditeur de la liste.
- Une recherche sans résultat ne prouve pas qu'une société n'existe pas.
- Certaines sociétés s'opposent à l'utilisation de leurs données à des fins de prospection. Folio le signale par `commercial_use_opt_out`.

## Vérifier une réponse

> Retrouve OVH à Roubaix et vérifie le SIREN 424761419. Pour les comptes clos le 31 août 2025, donne l'identifiant BODACC, la date de publication et le lien.

La réponse doit correspondre à l'[annonce du BODACC](https://www.bodacc.fr/pages/annonces-commerciales-detail/?q.id=id:C202600111941). La même fiche est consultable sans agent sur [folio.ordalie.com/company/FR/424761419](https://folio.ordalie.com/company/FR/424761419).

## Ressources

[Guide pour les agents](https://folio.ordalie.com/agents) · [Skills](skills) · [API HTTP](https://folio.ordalie.com/openapi.json) (sur clé) · [Conditions d'utilisation](https://folio.ordalie.com/terms), y compris l'usage commercial · [Confidentialité](https://folio.ordalie.com/privacy) · [support@ordalie.com](mailto:support@ordalie.com)

Folio est édité par [Ordalie](https://ordalie.com), société française, sans lien avec les administrations qui tiennent ces registres. Les skills et les manifestes de ce dépôt sont sous [licence MIT](LICENSE). Le serveur est un service hébergé dont le code n'est pas publié ici.
