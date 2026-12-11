# Documents de conception

La spec est la cible : elle dit ce que le système fait et selon quelles règles. Les quatre autres documents gravitent autour d'elle.

| Document | Rôle |
| --- | --- |
| `1-adr.md` | Les décisions d'architecture : contexte, décision, alternatives écartées, conséquences. La raison d'une règle de la spec se trouve ici |
| `2-spec.md` | La cible : le système et ses règles, quelle que soit la configuration d'une exécution |
| `3-backlog.md` | Les écarts entre la spec et le code. Chaque entrée énonce le changement et sa raison, issue d'un constat ou d'une mesure |
| `4-measurements.md` | Les mesures, numérotées `M1`, `M2`… Un chiffre cité ailleurs renvoie à son entrée |
| `5-known-issues.md` | Les problèmes connus. Une entrée est vérifiée dans le code avant d'être prise pour vraie |

## Règles de circulation

- Une règle va dans la spec, sa raison dans l'ADR, un chiffre dans les mesures.
- La spec ne renvoie à aucun autre document, avec une exception, la question non tranchée : une note `> **À revoir.**` dans la section concernée, dont le seul contenu est un lien vers l'entrée ouverte de l'ADR, par son titre exact. Quand l'entrée est acceptée, sa règle remplace la note.
- Les numéros d'ADR forment une seule suite. Une nouvelle entrée prend le numéro suivant.
- Un écart constaté entre la spec et le code devient une entrée du backlog.
