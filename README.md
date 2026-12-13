<p>
  ☕ <strong>Si cette intégration vous est utile, vous pouvez soutenir le projet :</strong>
</p>

<div style="white-space: nowrap; line-height: 0;">
  <a
    href="https://www.buymeacoffee.com/Marlboro62"
    target="_blank"
    rel="noopener noreferrer"
    style="display: inline-block; text-decoration: none; vertical-align: middle;"
  ><img
    src="https://img.buymeacoffee.com/button-api/?text=Offrir%20un%20caf%C3%A9&emoji=%E2%98%95&slug=Marlboro62&button_colour=FF5F5F&font_colour=ffffff&font_family=Cookie&outline_colour=000000&coffee_colour=FFDD00"
    alt="Offrir un café sur Buy Me a Coffee"
    height="45"
    style="display: block; border: 0;"
  ></a>&nbsp;&nbsp;<a
    href="https://ko-fi.com/M4M2QL45X"
    target="_blank"
    rel="noopener noreferrer"
    style="display: inline-block; text-decoration: none; vertical-align: middle;"
  ><img
    src="https://storage.ko-fi.com/cdn/kofi6.png?v=6"
    alt="Soutenir le projet sur Ko-fi"
    height="45"
    style="display: block; border: 0;"
  ></a>
</div>

# <img src="custom_components/orobnat/brand/icon.png" alt="" height="40" align="top"> Qualité de l'eau potable (Orobnat) pour Home Assistant

[![Release](https://img.shields.io/github/v/release/Marlboro62/ha-qualite-eau)](https://github.com/Marlboro62/ha-qualite-eau/releases)
[![HACS Default](https://img.shields.io/badge/HACS-Default-41BDF5.svg)](https://hacs.xyz/)
[![Marketplace Default](https://img.shields.io/badge/Marketplace-Default-41BDF5.svg)](https://www.home-assistant.io/integrations/marketplace/)
[![Licence](https://img.shields.io/github/license/Marlboro62/ha-qualite-eau)](LICENSE)
[![Home Assistant 2024.8+](https://img.shields.io/badge/Home%20Assistant-2024.8%2B-41BDF5.svg)](https://www.home-assistant.io/)

[![CI](https://img.shields.io/github/actions/workflow/status/Marlboro62/ha-qualite-eau/validate.yml?branch=main&label=CI)](https://github.com/Marlboro62/ha-qualite-eau/actions/workflows/validate.yml)
[![Activité des commits](https://img.shields.io/github/commit-activity/y/Marlboro62/ha-qualite-eau)](https://github.com/Marlboro62/ha-qualite-eau/commits/main)
[![Forum HACF](https://img.shields.io/badge/forum-HACF-green.svg)](https://forum.hacf.fr/t/84944)

Suivez la qualité de l'eau du robinet de votre commune, avec les **derniers résultats du contrôle sanitaire** publiés par les ARS sur [orobnat.sante.gouv.fr](https://orobnat.sante.gouv.fr) : nitrates, chlore, pH, dureté, bactéries, conformité…

Ces données sont souvent **plus récentes** (quelques jours) que celles de l'API Hub'Eau (plusieurs mois de décalage).

- Configuration entièrement à la souris : région → département → commune → réseau
- Un capteur par paramètre analysé, avec unité et historique (graphiques)
- Une **carte Lovelace** incluse, sans installation séparée
- Plusieurs communes possibles

🎮 **[Essayer la démo en ligne](https://marlboro62.github.io/ha-qualite-eau/docs/demo.html)** : la vraie carte avec des données simulées, sans installer Home Assistant.

| Sombre, bulletin complet | Clair, nitrates au-dessus de la limite (paramètres principaux) |
| --- | --- |
| ![Carte en thème sombre](https://raw.githubusercontent.com/Marlboro62/ha-qualite-eau/main/images/carte-sombre.png) | ![Carte en thème clair, non conforme](https://raw.githubusercontent.com/Marlboro62/ha-qualite-eau/main/images/carte-clair-non-conforme.png) |

*Aperçus avec une commune et des valeurs fictives.*

## Remerciements

Merci à **[Cede69](https://forum.hacf.fr/u/cede69)** pour l'idée de départ : son sujet sur le forum HACF, [Suivi de la qualité de l'eau en France](https://forum.hacf.fr/t/suivi-de-la-qualite-de-leau-en-france/85720), a montré que le site Orobnat publiait des résultats bien plus récents que Hub'Eau. Cette intégration en est née. 💧 Merci aussi à **[alju](https://forum.hacf.fr/u/alju)** pour l'idée de l'option « prélèvements de ma commune ».

## Installation

### Avec la Marketplace (ou HACS avant Home Assistant 2026.11)

[![Ouvrir dans Home Assistant](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=Marlboro62&repository=ha-qualite-eau&category=integration)

1. Ouvrez **Paramètres → Marketplace** (ou HACS avant la 2026.11), ou utilisez le bouton ci-dessus.
2. Cherchez **Qualité de l'eau (Orobnat)**, installez-la, puis **redémarrez Home Assistant**.

### Manuelle

Copiez le dossier `custom_components/orobnat` dans le dossier `custom_components` de votre configuration, puis redémarrez.

## Configuration

**Paramètres → Appareils et services → Ajouter une intégration → « Qualité de l'eau (Orobnat) »**, puis choisissez :

1. votre **région** ;
2. votre **département** ;
3. votre **commune** ;
4. votre **réseau de distribution** (seulement si la commune en a plusieurs).

Les listes viennent directement du site du ministère : aucun code à chercher. Recommencez pour ajouter une autre commune.

### Prélèvements de ma commune (option)

Un réseau dessert souvent plusieurs communes, et l'ARS prélève tour à tour dans chacune : le dernier bulletin du réseau peut venir d'une commune voisine. Toutes les communes d'un même réseau reçoivent **la même eau**, donc ce bulletin reste représentatif.

Pour n'afficher que les prélèvements faits dans votre commune : **Paramètres → Appareils et services → Qualité de l'eau (Orobnat) → Configurer**, puis cochez **Seulement les prélèvements faits à …**. L'intégration remonte alors les bulletins précédents jusqu'au dernier prélèvement fait dans votre commune, au plus 20 bulletins et 2 ans. Si elle n'en trouve pas, elle garde le dernier bulletin du réseau.

Le bulletin de votre commune peut être nettement plus ancien que celui du réseau. Les attributs du capteur de conformité indiquent la commune du prélèvement (`commune_prelevement`), le nombre de bulletins remontés (`bulletins_remontes`) et si un prélèvement de la commune a été trouvé (`prelevement_dans_la_commune`).

## Entités créées

Pour une commune « Lyon », l'appareil s'appelle **Eau Lyon** et contient :

| Entité | Exemple | Description |
|---|---|---|
| `sensor.eau_lyon_bulletin` | `Conforme` | Conformité globale du dernier bulletin. Les attributs contiennent tout le détail (utilisés par la carte). |
| `sensor.eau_lyon_date_du_prelevement` | `04/11/2026 11:11` | Date du dernier prélèvement |
| `sensor.eau_lyon_nitrates_en_no3` | `3.9 mg/L` | Un capteur par paramètre analysé |
| `sensor.eau_lyon_chlore_libre` | `0.06 mg(Cl2)/L` | … |
| `sensor.eau_lyon_ph` | `7.4` | … |

Bon à savoir :

- Une valeur « inférieure au seuil de détection » (par exemple `<0,1 NFU` ou `<1 n/(100mL)`) est enregistrée comme **0**. Le texte d'origine reste dans l'attribut `valeur_brute`, et l'attribut `inferieur_au_seuil` vaut `true`.
- Tous les prélèvements ne mesurent pas tous les paramètres. Chaque capteur garde **sa dernière valeur connue**, et l'attribut `date_prelevement` indique de quand elle date.
- Les attributs `limite_qualite` et `reference_qualite` donnent les seuils réglementaires.
- Le site est interrogé **toutes les 12 heures**. Inutile d'aller plus vite : les bulletins sont publiés tous les quelques jours ou semaines.

## Carte Lovelace

La carte est chargée automatiquement par l'intégration. Dans un tableau de bord : **Ajouter une carte → « Qualité de l'eau »**, ou en YAML :

```yaml
type: custom:qualite-eau-card
entity: sensor.eau_lyon_bulletin
```

Options :

| Option | Défaut | Description |
|---|---|---|
| `entity` | — | Le capteur **Bulletin** de la commune |
| `title` | `Eau du robinet – <commune>` | Titre de la carte |
| `conclusions` | `true` | Affiche le texte des conclusions sanitaires |
| `replier` | `false` | Replie les résultats d'analyses sous une ligne « 12 résultats d'analyses · 1 hors limite », à déplier d'un clic |
| `parametres` | tous | Liste de paramètres à afficher (début du nom), par exemple `[Nitrates, Chlore libre, pH, Titre hydrotimétrique]` |

Chaque paramètre a une pastille : 🟢 dans les normes, 🟠 référence de qualité non respectée, 🔴 limite de qualité dépassée.

### Carte « Panneau » (depuis la 1.3.0)

Une deuxième carte, dans le style des cartes [MyElectricalData](https://github.com/Marlboro62/content-card-linky-new) : en-tête avec la conformité bactériologique et physico-chimique, bloc principal (conformité, date du prélèvement, répartition des paramètres dans les normes, hors référence et hors limite), **tuiles** pour les paramètres clés avec une jauge de leurs normes et leur évolution depuis le prélèvement précédent, et **historique** du paramètre choisi (cliquez sur une tuile, puis sur un point). **Ajouter une carte → « Qualité de l'eau · Panneau »**, ou en YAML :

```yaml
type: custom:qualite-eau-panneau-card
entity: sensor.eau_lyon_bulletin
```

| Option | Défaut | Description |
|---|---|---|
| `entity` | — | Le capteur **Bulletin** de la commune |
| `title` | `Eau du robinet` | Titre de la carte |
| `theme` | `v2` | `v2` : bleu nuit ; `auto` : bleu nuit ou clair selon le mode de Home Assistant ; `ha` : couleurs du thème Home Assistant |
| `parametres` | `[Nitrates, Chlore libre, pH, Titre hydrotimétrique]` | Paramètres des tuiles (début du nom, dans l'ordre) |
| `historique` | `12` | Nombre de prélèvements dans le graphique ; `0` le masque |
| `conclusions` | `true` | Affiche les conclusions sanitaires |
| `liste` | `true` | Affiche tous les résultats, repliés sous une ligne |
| `font_size` | `100` | Taille du texte, de 70 à 150 % |

L'historique vient de l'enregistreur de Home Assistant : il se remplit au fil des bulletins, à partir de l'installation de l'intégration (deux ans au plus).

## Exemple d'automatisation

```yaml
automation:
  - alias: "Alerte eau non conforme"
    triggers:
      - trigger: state
        entity_id: sensor.eau_lyon_bulletin
        to: "Non conforme"
    actions:
      - action: notify.notify
        data:
          title: "💧 Eau du robinet"
          message: "{{ state_attr('sensor.eau_lyon_bulletin', 'conclusions') }}"
```

## Comment ça marche

Le site Orobnat n'a pas d'API. C'est une application web qui garde une **session** sur le serveur : il faut enchaîner les étapes du formulaire (département, commune, réseau, recherche) avec les mêmes cookies, sinon le site renvoie vers sante.gouv.fr. L'intégration reproduit ce parcours avec une simple requête HTTP, sans navigateur ni Selenium. Elle lit ensuite le tableau de résultats.

Si le site change de présentation, l'intégration peut cesser de fonctionner : ouvrez une *issue*.

## Source des données

Ministère de la Santé et de la Prévention, Agences régionales de santé : résultats du contrôle sanitaire des eaux destinées à la consommation humaine. Cette intégration n'est pas affiliée au ministère.

## Licence

[AGPL-3.0](LICENSE) © 2026 Marlboro62
