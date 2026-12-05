# n8n i18n

[English](../README.md) | [简体中文](README.zh-CN.md) | [繁體中文](README.zh-TW.md) | [Español](README.es.md) | [العربية](README.ar.md) | **Français** | [Português](README.pt.md) | [Русский](README.ru.md) | [Deutsch](README.de.md) | [日本語](README.ja.md) | [Tiếng Việt](README.vi.md) | [한국어](README.ko.md) | [ไทย](README.th.md)

Images de conteneur de [n8n](https://github.com/n8n-io/n8n) dont l’interface de l’éditeur est disponible dans 12 langues supplémentaires. Chaque image est construite à partir du code source d’une version stable officielle de n8n ; elle fonctionne donc exactement comme l’image officielle de la même version.

> [!NOTE]
> Ce projet communautaire n’est pas officiel. Il n’est ni affilié à n8n GmbH ni approuvé par elle. Toutes les traductions de l’interface sont produites par traduction automatique à l’aide d’un grand modèle de langage et n’ont pas été relues par des locuteurs natifs ; certaines formulations peuvent donc être inexactes. Les traductions de ce README sont elles aussi automatiques ; en cas de divergence, la version anglaise fait foi.

## Langues prises en charge

| Langue | Code |
| --- | --- |
| 简体中文 | `zh-CN` |
| 繁體中文 | `zh-TW` |
| Español | `es` |
| العربية | `ar` |
| Français | `fr` |
| Português | `pt` |
| Русский | `ru` |
| Deutsch | `de` |
| 日本語 | `ja` |
| Tiếng Việt | `vi` |
| 한국어 | `ko` |
| ไทย | `th` |

> [!NOTE]
> Les langues sont classées par nombre total de locuteurs dans le monde (langue maternelle et langue seconde), du plus grand au plus petit, d’après [Ethnologue](https://www.ethnologue.com/). Les liens de langue en haut de cette page suivent le même ordre.

L’anglais (`en`) est intégré à n8n et reste la langue par défaut.

## Utiliser l’image

Démarrez n8n avec le code de langue dans `N8N_DEFAULT_LOCALE` :

```bash
docker volume create n8n_data

docker run -it --rm \
  --name n8n \
  -p 5678:5678 \
  -e N8N_DEFAULT_LOCALE=fr \
  -v n8n_data:/home/node/.n8n \
  ghcr.io/malonzhao/n8n-i18n:latest
```

Ouvrez ensuite <http://localhost:5678>. Avec Docker Compose, définissez la même image et la même variable :

```yaml
services:
  n8n:
    image: ghcr.io/malonzhao/n8n-i18n:latest
    environment:
      - N8N_DEFAULT_LOCALE=fr
```

- Sans `N8N_DEFAULT_LOCALE`, ou avec un code absent du tableau ci-dessus, l’éditeur s’affiche en anglais.
- Le port, l’utilisateur, le point d’entrée et le répertoire de données sont identiques à ceux de l’image officielle. Pour basculer un déploiement existant, remplacez le nom de l’image officielle par `ghcr.io/malonzhao/n8n-i18n` en conservant tous les autres paramètres. Toutes les versions upstream ne sont pas publiées ici ; choisissez donc un tag de version listé sur la page [Releases](https://github.com/malonzhao/n8n-i18n/releases).
- Les traductions couvrent l’interface de l’éditeur. Les textes issus des définitions des nœuds, comme les descriptions des nœuds et des paramètres, restent en anglais.

## Tags de l’image

| Tag | Signification |
| --- | --- |
| `X.Y.Z` | La version `n8n@X.Y.Z` de n8n. Le tag correspond à la version upstream sans le préfixe `n8n@`. |
| `latest` | La version stable upstream la plus récente publiée par ce dépôt. |

- Chaque tag fournit des images pour `linux/amd64` et `linux/arm64`.
- Seules les versions stables upstream sont publiées. Les préversions et les anciennes branches de versions ne sont pas construites automatiquement.
- La page [Releases](https://github.com/malonzhao/n8n-i18n/releases) liste les versions publiées. En production, fixez un tag de version afin que les mises à jour n’aient lieu que lorsque vous le décidez.

## Fonctionnement

Un pipeline GitHub Actions s’exécute toutes les 6 heures et passe par quatre étapes :

1. **Synchronisation** : il récupère la dernière version stable de n8n et place le sous-module `n8n` de ce dépôt sur le commit du tag de cette version. Le sous-module sert de référence de version aux étapes suivantes.
2. **Traduction** : il extrait les textes anglais de l’interface de cette version et ne traduit dans chaque langue que les textes nouveaux ou modifiés. Les textes supprimés upstream sont également retirés des traductions. Les résultats sont commités dans `locales/`.
3. **Publication** : il crée un tag portant le même nom que celui d’upstream, par exemple `n8n@X.Y.Z`, ainsi qu’une GitHub Release.
4. **Construction** : il récupère le code source upstream de cette version et applique l’overlay i18n. L’overlay ajoute à l’éditeur un petit script de démarrage et un chargeur de langues, et fournit les traductions sous forme de fichiers statiques. n8n est ensuite entièrement compilé puis empaqueté avec la construction Docker d’upstream pour les deux architectures.

Si la dernière version est déjà publiée, le pipeline s’arrête après la première étape. À l’exécution, l’éditeur lit la langue par défaut dans les paramètres du serveur et charge la traduction correspondante avant de démarrer.

Organisation du dépôt :

- `config.json` : les langues, leurs glossaires et les paramètres de traduction.
- `scripts/` : les scripts qui génèrent la source de traduction, traduisent, fusionnent les résultats et appliquent l’overlay.
- `overlay/` : les fichiers que l’overlay ajoute à l’éditeur.
- `locales/` et `state/` : les traductions et l’état de traduction de chaque langue.
- `n8n/` : le dépôt n8n upstream sous forme de sous-module.
- `.github/workflows/` : le pipeline et ses étapes, chacune pouvant aussi être exécutée manuellement.

## Licence

n8n est développé par n8n GmbH. Son code source, et donc les images construites à partir de celui-ci, sont soumis aux licences upstream : la [Sustainable Use License](https://github.com/n8n-io/n8n/blob/master/LICENSE.md) et la [n8n Enterprise License](https://github.com/n8n-io/n8n/blob/master/LICENSE_EE.md). Utilisez les images selon les mêmes conditions que les images officielles de n8n. « n8n » est une marque de n8n GmbH ; ce projet n’utilise ce nom que pour désigner le logiciel upstream.
