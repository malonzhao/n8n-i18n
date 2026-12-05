# n8n i18n

[English](../README.md) | [简体中文](README.zh-CN.md) | [繁體中文](README.zh-TW.md) | [Español](README.es.md) | [العربية](README.ar.md) | [Français](README.fr.md) | **Português** | [Русский](README.ru.md) | [Deutsch](README.de.md) | [日本語](README.ja.md) | [Tiếng Việt](README.vi.md) | [한국어](README.ko.md) | [ไทย](README.th.md)

Imagens de contêiner do [n8n](https://github.com/n8n-io/n8n) cuja interface do editor está disponível em mais 12 idiomas. Cada imagem é compilada a partir do código-fonte de uma versão estável oficial do n8n e, por isso, funciona exatamente como a imagem oficial da mesma versão.

> [!NOTE]
> Este é um projeto comunitário não oficial. Não tem qualquer ligação com a n8n GmbH nem é endossado por ela. Todas as traduções da interface são geradas por tradução automática com um modelo de linguagem de grande escala e não foram revistas por falantes nativos, pelo que algumas expressões podem ser imprecisas. As traduções deste README também são automáticas; em caso de divergência, prevalece a versão em inglês.

## Idiomas suportados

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
> Os idiomas estão ordenados pelo número total de falantes no mundo (nativos e de segunda língua), do maior para o menor, segundo o [Ethnologue](https://www.ethnologue.com/). As ligações de idioma no topo desta página seguem a mesma ordem.

O inglês (`en`) está integrado no n8n e continua a ser o idioma predefinido.

## Usar a imagem

Inicie o n8n com o código do idioma em `N8N_DEFAULT_LOCALE`:

```bash
docker volume create n8n_data

docker run -it --rm \
  --name n8n \
  -p 5678:5678 \
  -e N8N_DEFAULT_LOCALE=pt \
  -v n8n_data:/home/node/.n8n \
  ghcr.io/malonzhao/n8n-i18n:latest
```

Depois abra <http://localhost:5678>. Com o Docker Compose, defina a mesma imagem e a mesma variável:

```yaml
services:
  n8n:
    image: ghcr.io/malonzhao/n8n-i18n:latest
    environment:
      - N8N_DEFAULT_LOCALE=pt
```

- Sem `N8N_DEFAULT_LOCALE`, ou com um código que não conste da tabela acima, o editor aparece em inglês.
- A porta, o utilizador, o ponto de entrada e o diretório de dados são os mesmos da imagem oficial. Para mudar uma instalação existente, substitua o nome da imagem oficial por `ghcr.io/malonzhao/n8n-i18n` e mantenha todas as outras definições. Nem todas as versões upstream são publicadas aqui, por isso escolha uma tag de versão listada na página [Releases](https://github.com/malonzhao/n8n-i18n/releases).
- As traduções abrangem a interface do editor. Os textos que vêm das definições dos nós, como as descrições de nós e parâmetros, continuam em inglês.

## Tags da imagem

| Tag | Significado |
| --- | --- |
| `X.Y.Z` | A versão `n8n@X.Y.Z` do n8n. A tag é a versão upstream sem o prefixo `n8n@`. |
| `latest` | A versão estável upstream mais recente que este repositório publicou. |

- Cada tag disponibiliza imagens para `linux/amd64` e `linux/arm64`.
- Só são publicadas as versões estáveis upstream. As pré-versões e as linhas de versões antigas não são compiladas automaticamente.
- A página [Releases](https://github.com/malonzhao/n8n-i18n/releases) lista as versões publicadas. Em produção, fixe uma tag de versão para que as atualizações só aconteçam quando decidir.

## Como funciona

Um pipeline do GitHub Actions é executado a cada 6 horas e passa por quatro etapas:

1. **Sincronização**: obtém a versão estável mais recente do n8n e move o submódulo `n8n` deste repositório para o commit da tag dessa versão. O submódulo é a referência de versão para as etapas seguintes.
2. **Tradução**: extrai os textos da interface em inglês dessa versão e traduz para cada idioma apenas os textos novos ou alterados. Os textos removidos upstream também são removidos das traduções. Os resultados são registados em `locales/`.
3. **Publicação**: cria uma tag com o mesmo nome da tag upstream, como `n8n@X.Y.Z`, e uma GitHub Release.
4. **Compilação**: obtém o código-fonte upstream dessa versão e aplica o overlay de i18n. O overlay acrescenta ao editor um pequeno script de arranque e um carregador de idiomas, e inclui as traduções como ficheiros estáticos. Em seguida, o n8n é compilado por completo e empacotado com a compilação Docker do upstream para as duas arquiteturas.

Se a versão mais recente já estiver publicada, o pipeline termina após a primeira etapa. Em execução, o editor lê o idioma predefinido nas definições do servidor e carrega a tradução correspondente antes de arrancar.

Estrutura do repositório:

- `config.json`: os idiomas, os respetivos glossários e as definições de tradução.
- `scripts/`: os scripts que geram a fonte de tradução, traduzem, combinam os resultados e aplicam o overlay.
- `overlay/`: os ficheiros que o overlay acrescenta ao editor.
- `locales/` e `state/`: as traduções e o estado de tradução de cada idioma.
- `n8n/`: o repositório upstream do n8n como submódulo.
- `.github/workflows/`: o pipeline e as suas etapas, cada uma das quais também pode ser executada manualmente.

## Licença

O n8n é desenvolvido pela n8n GmbH. O seu código-fonte e, por conseguinte, as imagens compiladas a partir dele estão sujeitos às licenças upstream: a [Sustainable Use License](https://github.com/n8n-io/n8n/blob/master/LICENSE.md) e a [n8n Enterprise License](https://github.com/n8n-io/n8n/blob/master/LICENSE_EE.md). Utilize as imagens nos mesmos termos que as imagens oficiais do n8n. «n8n» é uma marca registada da n8n GmbH, e este projeto usa o nome apenas para se referir ao software upstream.
