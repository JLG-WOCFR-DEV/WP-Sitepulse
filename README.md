<!-- readme-explicatif-fr -->

# Sitepulse · Prendre le pouls d’un site WordPress

Consulter les indicateurs techniques, paramètres de diagnostic, erreurs et mesures liées aux extensions d’un site.

*Version documentée sur la branche `main`, révision `c51f70ba`.*

![Tableau de bord Sitepulse sur un site WordPress de démonstration.](docs/readme/01-apercu.webp)

*Tableau de bord Sitepulse sur un site WordPress de démonstration.* [Source](https://github.com/JLG-WOCFR-DEV/WP-Sitepulse/blob/c51f70bac74102e1bed0d7d5037fb851c09872ac/sitepulse_FR/sitepulse.php)

## L’idée centrale

Chaque module collecte une famille de signaux. Le tableau de bord rassemble ces observations et les exports conservent leur contexte pour la comparaison.

## Suivre le code

- [`sitepulse_FR/sitepulse.php`](https://github.com/JLG-WOCFR-DEV/WP-Sitepulse/blob/c51f70bac74102e1bed0d7d5037fb851c09872ac/sitepulse_FR/sitepulse.php)
- [`sitepulse_FR/modules/dashboard/render.php`](https://github.com/JLG-WOCFR-DEV/WP-Sitepulse/blob/c51f70bac74102e1bed0d7d5037fb851c09872ac/sitepulse_FR/modules/dashboard/render.php)
- [`sitepulse_FR/includes/plugin-impact-tracker.php`](https://github.com/JLG-WOCFR-DEV/WP-Sitepulse/blob/c51f70bac74102e1bed0d7d5037fb851c09872ac/sitepulse_FR/includes/plugin-impact-tracker.php)
- [`sitepulse_FR/modules/resource-monitor/export.php`](https://github.com/JLG-WOCFR-DEV/WP-Sitepulse/blob/c51f70bac74102e1bed0d7d5037fb851c09872ac/sitepulse_FR/modules/resource-monitor/export.php)

## Stack technique

WordPress, PHP, JavaScript, blocs de prévisualisation et exports de diagnostic.

## Essayer

Sur un site de test, consulter l’état initial, activer une extension de démonstration et comparer les mesures en gardant le scénario stable.

Installer ou copier le dossier du plugin sur un site WordPress de test, puis activer l’extension dans l’administration.

## Pour aller plus loin

- [Guide d’origine](README-GUIDE.md)
- [Tutoriel Nodevember de yapitw, modèle éditorial](https://github.com/yapitw/nodevember/blob/main/2026/day02-furniture-v3-corner/tutorial/README.md)
