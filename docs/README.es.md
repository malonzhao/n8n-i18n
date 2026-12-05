# n8n i18n

[English](../README.md) | [简体中文](README.zh-CN.md) | [繁體中文](README.zh-TW.md) | **Español** | [العربية](README.ar.md) | [Français](README.fr.md) | [Português](README.pt.md) | [Русский](README.ru.md) | [Deutsch](README.de.md) | [日本語](README.ja.md) | [Tiếng Việt](README.vi.md) | [한국어](README.ko.md) | [ไทย](README.th.md)

Imágenes de contenedor de [n8n](https://github.com/n8n-io/n8n) cuya interfaz del editor está disponible en 12 idiomas más. Cada imagen se compila a partir del código fuente de una versión estable oficial de n8n, por lo que funciona exactamente igual que la imagen oficial de la misma versión.

> [!NOTE]
> Este es un proyecto comunitario no oficial. No está afiliado a n8n GmbH ni cuenta con su respaldo. Todas las traducciones de la interfaz se generan mediante traducción automática con un modelo de lenguaje grande y no han sido revisadas por hablantes nativos, por lo que algunas expresiones pueden ser imprecisas. Las traducciones de este README también son automáticas; si difieren, prevalece la versión en inglés.

## Idiomas compatibles

| Idioma | Código |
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
> Los idiomas se ordenan de mayor a menor número total de hablantes en el mundo (nativos y de segunda lengua), según [Ethnologue](https://www.ethnologue.com/). Los enlaces de idioma de la parte superior de esta página siguen el mismo orden.

El inglés (`en`) viene integrado en n8n y sigue siendo el idioma predeterminado.

## Uso de la imagen

Inicia n8n con el código de idioma en `N8N_DEFAULT_LOCALE`:

```bash
docker volume create n8n_data

docker run -it --rm \
  --name n8n \
  -p 5678:5678 \
  -e N8N_DEFAULT_LOCALE=es \
  -v n8n_data:/home/node/.n8n \
  ghcr.io/malonzhao/n8n-i18n:latest
```

Después abre <http://localhost:5678>. Con Docker Compose, configura la misma imagen y la misma variable:

```yaml
services:
  n8n:
    image: ghcr.io/malonzhao/n8n-i18n:latest
    environment:
      - N8N_DEFAULT_LOCALE=es
```

- Sin `N8N_DEFAULT_LOCALE`, o con un código que no figure en la tabla anterior, el editor se muestra en inglés.
- El puerto, el usuario, el punto de entrada y el directorio de datos son los mismos que en la imagen oficial. Para cambiar un despliegue existente, sustituye el nombre de la imagen oficial por `ghcr.io/malonzhao/n8n-i18n` y conserva el resto de la configuración. No todas las versiones de upstream se publican aquí, así que elige una etiqueta de versión que aparezca en la página de [Releases](https://github.com/malonzhao/n8n-i18n/releases).
- Las traducciones cubren la interfaz del editor. Los textos que proceden de las definiciones de los nodos, como las descripciones de nodos y parámetros, permanecen en inglés.

## Etiquetas de la imagen

| Etiqueta | Significado |
| --- | --- |
| `X.Y.Z` | La versión `n8n@X.Y.Z` de n8n. La etiqueta es la versión de upstream sin el prefijo `n8n@`. |
| `latest` | La versión estable de upstream más reciente que ha publicado este repositorio. |

- Cada etiqueta ofrece imágenes para `linux/amd64` y `linux/arm64`.
- Solo se publican las versiones estables de upstream. Las versiones preliminares y las líneas de versiones antiguas no se compilan automáticamente.
- La página de [Releases](https://github.com/malonzhao/n8n-i18n/releases) muestra las versiones publicadas. En producción, fija una etiqueta de versión para que las actualizaciones ocurran solo cuando tú lo decidas.

## Cómo funciona

Un pipeline de GitHub Actions se ejecuta cada 6 horas y pasa por cuatro etapas:

1. **Sincronización**: obtiene la última versión estable de n8n y mueve el submódulo `n8n` de este repositorio al commit del tag de esa versión. El submódulo es la referencia de versión para las etapas siguientes.
2. **Traducción**: extrae los textos de la interfaz en inglés de esa versión y traduce a cada idioma solo los textos nuevos o modificados. Los textos que se eliminaron en upstream también se eliminan de las traducciones. Los resultados se confirman en `locales/`.
3. **Publicación**: crea un tag con el mismo nombre que el de upstream, como `n8n@X.Y.Z`, y una GitHub Release.
4. **Compilación**: obtiene el código fuente de upstream de esa versión y aplica el overlay de i18n. El overlay añade al editor un pequeño script de arranque y un cargador de idiomas, e incluye las traducciones como archivos estáticos. Después se compila n8n por completo y se empaqueta con la compilación Docker de upstream para ambas arquitecturas.

Si la última versión ya está publicada, el pipeline se detiene tras la primera etapa. En tiempo de ejecución, el editor lee el idioma predeterminado de la configuración del servidor y carga la traducción correspondiente antes de iniciarse.

Estructura del repositorio:

- `config.json`: los idiomas, sus glosarios y la configuración de traducción.
- `scripts/`: los scripts que generan la fuente de traducción, traducen, combinan los resultados y aplican el overlay.
- `overlay/`: los archivos que el overlay añade al editor.
- `locales/` y `state/`: las traducciones y el estado de traducción de cada idioma.
- `n8n/`: el repositorio de n8n de upstream como submódulo.
- `.github/workflows/`: el pipeline y sus etapas, cada una de las cuales también se puede ejecutar manualmente.

## Licencia

n8n está desarrollado por n8n GmbH. Su código fuente, y por tanto las imágenes compiladas a partir de él, están sujetos a las licencias de upstream: la [Sustainable Use License](https://github.com/n8n-io/n8n/blob/master/LICENSE.md) y la [n8n Enterprise License](https://github.com/n8n-io/n8n/blob/master/LICENSE_EE.md). Usa las imágenes en los mismos términos que las imágenes oficiales de n8n. «n8n» es una marca registrada de n8n GmbH, y este proyecto usa el nombre solo para referirse al software original.
