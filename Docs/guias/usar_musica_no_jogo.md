# Tutorial: Como usar músicas no Minecraft
[![Voltar a Pagina Principal](https://img.shields.io/badge/⬅️_Voltar_a_Pagina_Principal-333333?style=for-the-badge)](..)

Guia para adicionar músicas personalizadas no Minecraft Java Edition via **Resource Pack** e para entender as opções de áudio em servidores com **OpenAudioMC**, **NoteBlockAPI** e **Geyser** (jogadores Bedrock).

> **Compatibilidade:** o guia cobre Java Edition **1.16+**. A estrutura de Resource Pack é estável, mas o campo `pack_format` muda a cada versão principal. Consulte a tabela na [Minecraft Wiki][wiki-pack-format] antes de publicar o pack.

<a id="indice"></a>
## Índice

- [1. Visão geral](#1-visão-geral)
- [2. Resource Pack (Java Edition)](#2-resource-pack-java-edition)
  - [2.1 Estrutura de pastas](#21-estrutura-de-pastas)
  - [2.2 pack.mcmeta](#22-packmcmeta)
  - [2.3 Converter áudio para .ogg](#23-converter-áudio-para-ogg)
  - [2.4 Adicionar ou substituir sons](#24-adicionar-ou-substituir-sons)
  - [2.5 sounds.json](#25-soundsjson)
  - [2.6 Legendas](#26-legendas)
  - [2.7 Testar e distribuir](#27-testar-e-distribuir)
- [3. Plugins e integrações de servidor](#3-plugins-e-integrações-de-servidor)
  - [3.1 OpenAudioMC](#31-openaudiomc)
  - [3.2 NoteBlockAPI](#32-noteblockapi)
  - [3.3 Geyser (jogadores Bedrock)](#33-geyser-jogadores-bedrock)
- [4. Bedrock Edition (estrutura de pack)](#4-bedrock-edition-estrutura-de-pack)
- [5. Solução de problemas](#5-solução-de-problemas)
- [6. Checklist](#6-checklist)
- [7. Fontes confiáveis](#7-fontes-confiáveis)

---

## 1. Visão geral

Para tocar músicas no Minecraft, existem caminhos diferentes:

| Método | Uso ideal | Observação |
|---|---|---|
| Resource Pack (Java) | Substituir/adicionar músicas no cliente Java | Funciona offline e não depende de plugin |
| OpenAudioMC | Rádio, música ambiente e voz por proximidade | Streaming via navegador; não usa Resource Pack para tocar a música |
| NoteBlockAPI | Tocar músicas `.nbs` por plugins compatíveis | É uma biblioteca, não um plugin standalone |
| Geyser + pack Bedrock | Servidores com jogadores Bedrock | Geyser **não converte** packs Java automaticamente; é preciso um pack Bedrock separado |

<div align="left">
  <a href="#indice">
    <img src="https://img.shields.io/badge/%E2%AC%86%EF%B8%8F_Voltar_ao_%C3%8Dndice-2b3137?style=for-the-badge" alt="Voltar ao Índice" />
  </a>
</div>

---

## 2. Resource Pack (Java Edition)

### 2.1 Estrutura de pastas

Crie uma pasta para o pack com esta estrutura:

```text
MeuPack/
├── pack.mcmeta
└── assets/
    └── minecraft/
        ├── sounds.json
        ├── sounds/
        │   └── music/
        │       └── minha_musica.ogg
        └── lang/
            └── en_us.json
```

Regras importantes:

- Use **letras minúsculas** em nomes de arquivos e pastas.
- Evite acentos, espaços e caracteres especiais.
- O arquivo de áudio deve ser **`.ogg` (Ogg Vorbis)**. MP3, WAV e FLAC não são reproduzidos diretamente pelo Java Edition.
- O `sounds.json` fica em `assets/minecraft/sounds.json`, **não** dentro da pasta `sounds/`.

### 2.2 pack.mcmeta

Na raiz do pack, crie o `pack.mcmeta`:

```json
{
  "pack": {
    "pack_format": 6,
    "description": "Músicas do servidor"
  }
}
```

> **Atenção:** o valor `6` vale apenas para **1.16.2–1.16.5**. Cada versão principal do Minecraft usa um `pack_format` diferente. Não existe um valor único que funcione de 1.16 a 1.21+. Substitua pelo número correspondente à **sua** versão, usando a tabela abaixo ou a [tabela oficial na Minecraft Wiki][wiki-pack-format].

**Dica (1.20.5+):** é possível declarar um intervalo de versões com o campo `supported_formats`, por exemplo:
```json
{
  "pack": {
    "pack_format": 42,
    "supported_formats": [42, 46],
    "description": "Músicas do servidor"
  }
}
```
> Isso evita o aviso de "pack incompatível" em versões dentro do intervalo.

A partir da versão 1.21.9, o campo `pack_format` foi substituído por `min_format/max_format`.
```json
{
  "pack": {
    "min_format": 46,
    "max_format": 46,
    "description": "Músicas do servidor"
  }
}
```
> O campo `"description"` é exibido truncado na interface. Mantenha-o curto.

| Versão (Java) | `pack_format` |
|---|---|
| 1.16.2 – 1.16.5 | **6** |
| 1.17 – 1.17.1 | **7** |
| 1.18 – 1.18.2 | **8** |
| 1.19.4 | **13** |
| 1.20 – 1.20.1 | **15** |
| 1.21 – 1.21.1 | **34** |

> Os valores acima se referem a resourcepacks, não datapacks.

### 2.3 Converter áudio para .ogg

Se o arquivo original for MP3, converta para Ogg Vorbis antes de usar. Exemplo com FFmpeg:

```bash
ffmpeg -i entrada.mp3 -c:a libvorbis -q:a 5 assets/minecraft/sounds/music/minha_musica.ogg
```

Também é possível usar Audacity ou outro conversor confiável. 
> ⚠️ Ogg Opus não funciona no Java Edition

### 2.4 Adicionar ou substituir sons

Existem dois cenários:

1. **Substituir uma música vanilla**  
   Coloque o `.ogg` no mesmo caminho e com o mesmo nome do arquivo original. Para substituições simples de arquivo direto, o `sounds.json` costuma ser opcional; porém, se a música não tocar ou continuar tocando a original, declare o evento no `sounds.json` com `"replace": true`.

2. **Adicionar uma música/evento novo**  
   Use um evento personalizado, como `music.minha_musica`, e registre-o no `sounds.json`.

Para tocar manualmente no jogo:

```mcfunction
/playsound music.minha_musica music @a ~ ~ ~ 1.0 1.0 1.0
```

> O canal `music` é o mais adequado para músicas. `master` também funciona, mas `music` respeita o volume específico de música do jogador.

### 2.5 sounds.json

Exemplo de `assets/minecraft/sounds.json` para um evento personalizado:

```json
{
  "music.minha_musica": {
    "subtitle": "subtitles.music.minha_musica",
    "replace": false,
    "sounds": [
      {
        "name": "music/minha_musica",
        "stream": true,
        "weight": 10
      }
    ]
  }
}
```

Campos importantes:

- `"replace": false`  
  Adiciona o som à lista do evento. Para substituir um evento vanilla existente, use `"replace": true`.
- `"name": "music/minha_musica"`  
  Caminho relativo a `assets/minecraft/sounds/`, **sem** a extensão `.ogg`.
- `"stream": true`  
  Recomendado para músicas longas. Evita carregar o arquivo inteiro na memória.
- `"weight": 10`  
  Peso de seleção caso existam várias músicas no mesmo evento.
- `"subtitle"`  
  Chave de tradução para legendas.

> **Você não precisa copiar o `sounds.json` vanilla inteiro.** Declare apenas os eventos que deseja alterar; os demais continuam usando o arquivo original do jogo.

### 2.6 Legendas

Crie `assets/minecraft/lang/en_us.json`:

```json
{
  "subtitles.music.minha_musica": "Minha Música - Artista"
}
```

Isso permite que jogadores com legendas ativadas vejam o nome da música.

### 2.7 Testar e distribuir

1. Coloque o pack na pasta `resourcepacks/` do cliente.
2. Ative o pack em **Opções > Pacotes de Recursos**.
3. Use `F3 + T` para recarregar os recursos no Java Edition.
4. Para distribuir, compacte o conteúdo do pack em `.zip`:
    - O `pack.mcmeta` deve ficar na raiz do `.zip`.
    - A pasta `assets/` também deve estar na raiz.
    - Não compacte a pasta pai inteira.
5. Para distribuir via servidor (sem instalar manualmente em cada cliente), use server.properties:
```
resource-pack=https://exemplo.com/MeuPack.zip
resource-pack-sha1=<sha1_do_zip_em_minusculo>
require-resource-pack=true
```
> Limite máximo de download automático do cliente: 250MB por pacote nas versões recentes.

<div align="left">
  <a href="#indice">
    <img src="https://img.shields.io/badge/%E2%AC%86%EF%B8%8F_Voltar_ao_%C3%8Dndice-2b3137?style=for-the-badge" alt="Voltar ao Índice" />
  </a>
</div>

---

## 3. Plugins e integrações de servidor

### 3.1 OpenAudioMC

**O que é:** plugin de streaming de áudio via navegador, usado para rádio, música ambiente e chat de voz por proximidade.

**Não é:** um sistema de Resource Pack para tocar `.ogg` no cliente.

> **Requisito:** o jogador precisa de **acesso à internet** e do cliente web do OpenAudioMC aberto. Não funciona offline como o Resource Pack.

Instalação básica:

1. Baixe o `.jar` pela página oficial/documentação.
2. Coloque em `plugins/`.
3. Reinicie o servidor.
4. Siga a configuração inicial indicada pela documentação oficial.

[Documentação oficial][openaudiomc-docs]

### 3.2 NoteBlockAPI

**O que é:** biblioteca para outros plugins tocarem músicas no formato `.nbs`, criadas no OpenNoteBlockStudio.

**Não é:** um plugin standalone que toca `.ogg` sozinho. **Sem um plugin compatível instalado, a API sozinha não toca nada** — ela só fornece a base para outros plugins.

Instalação básica:

1. Baixe o `.jar` da API.
2. Coloque em `plugins/`.
3. Instale o plugin principal que utiliza a NoteBlockAPI.
4. Crie ou converta músicas no [OpenNoteBlockStudio][opennbs].

[Página da API][noteblockapi-modrinth]

### 3.3 Geyser (jogadores Bedrock)

**Ponto essencial:** o Geyser **não converte** Resource Packs do Java para o Bedrock automaticamente. Jogadores Bedrock precisam de um pack no **formato Bedrock** (`manifest.json` + `sound_definitions.json`), como descrito na seção 4.

Existem dois caminhos para entregar as músicas aos jogadores Bedrock:

#### Opção A — Pack Bedrock já pronto (mais simples)

Se você já tem um pack Bedrock, ele pode estar em **`.zip`** ou **`.mcpack`** — o Geyser aceita os dois formatos. Coloque-o na pasta `packs` do Geyser e reinicie o servidor ou recarregue o Geyser.

Local da pasta `packs` conforme a instalação:

- **Geyser Standalone:** `/packs/` na raiz.
- **Fabric/NeoForge:** `config/Geyser-<platform>/packs/`.
- **Outras plataformas (Spigot/Paper, etc.):** `plugins/Geyser-<platform>/packs/`.

#### Opção B — Converter o pack Java

Se você quer reaproveitar o pack da seção 2, use uma ferramenta de conversão.

- **Thunder:** conversor para packs que **modificam assets vanilla** (ex.: substituir uma música existente). É um aplicativo Java; após converter, coloque o pack gerado na pasta `packs` do Geyser.
- **Rainbow:** mod client-side (Fabric) para packs que **adicionam conteúdo customizado** (ex.: eventos de som novos). Use `/rainbow auto sounds` para mapear os sons customizados; o Rainbow gera o pack Bedrock e os mappings para o Geyser.

> Faça testes no Bedrock antes de dar como finalizado

<div align="left">
  <a href="#indice">
    <img src="https://img.shields.io/badge/%E2%AC%86%EF%B8%8F_Voltar_ao_%C3%8Dndice-2b3137?style=for-the-badge" alt="Voltar ao Índice" />
  </a>
</div>

---

## 4. Bedrock Edition (estrutura de pack)

No Bedrock Edition, o resource pack usa `manifest.json` na raiz e `sounds/sound_definitions.json` para mapear os eventos de som.
> Estrutura mínima de pastas

```
MeuPack_Bedrock/
├── manifest.json
└── sounds/
    ├── sound_definitions.json
    └── music/
        └── minha_musica.ogg

```

**`manifest.json`** (use UUIDs v4 únicos):

```json
{
  "format_version": 2,
  "header": {
    "name": "Músicas do Servidor",
    "description": "Pack Bedrock",
    "uuid": "UUID_1",
    "version": [1, 0, 0],
    "min_engine_version": [1, 20, 0]
  },
  "modules": [
    {
      "type": "resources",
      "uuid": "UUID_2",
      "version": [1, 0, 0]
    }
  ]
}

```

**`sounds/sound_definitions.json`**:

```json
{
  "format_version": "1.14.0",
  "sound_definitions": {
    "music.minha_musica": {
      "category": "music",
      "sounds": [
        { "name": "sounds/music/minha_musica", "stream": true }
      ]
    }
  }
}

```

Compacte o **conteúdo** da pasta em `.zip` (ou `.mcpack`) e coloque na pasta `packs` do Geyser.

[Consulte a documentação oficial da Microsoft Learn][mslearn-custom-sounds]

<div align="left">
  <a href="#indice">
    <img src="https://img.shields.io/badge/%E2%AC%86%EF%B8%8F_Voltar_ao_%C3%8Dndice-2b3137?style=for-the-badge" alt="Voltar ao Índice" />
  </a>
</div>

---

## 5. Solução de problemas

| Problema | Causa provável | Solução |
|---|---|---|
| O pack não aparece | Estrutura incorreta ou ZIP errado | Verifique se `pack.mcmeta` está na raiz do ZIP |
| O pack aparece, mas o som não toca | Arquivo não é `.ogg` | Converta para Ogg Vorbis |
| O som não toca | Caminho errado no `sounds.json` | Use caminho relativo a `sounds/`, sem `.ogg` |
| O jogo trava ou corta música longa | `stream` desativado | Use `"stream": true` |
| Música vanilla continua tocando | Evento não substituído | Use `"replace": true` no evento correto |
| JSON inválido | Vírgula/chave sobrando | Valide em um site como **jsonlint.com** e salve em **UTF-8 sem BOM** |
| Nome do arquivo não funciona | Maiúsculas, acentos ou espaços | Renomeie tudo para minúsculo, sem acentos |
| **Jogador Bedrock não ouve a música** | Pack Java não é lido pelo Bedrock via Geyser | Use um pack Bedrock na pasta `packs` do Geyser (seção 3.3) |
| Pack não baixa / jogador fica com versão antiga | URL não é download direto ou sha1 desatualizado | Teste a URL no navegador; gere o sha1 de novo após alterar o .zip |
| Pack não baixa em arquivos pesados | Ultrapassou o limite de 250 MB do cliente | Reduza a qualidade no FFmpeg ou divida o pack |

<div align="left">
  <a href="#indice">
    <img src="https://img.shields.io/badge/%E2%AC%86%EF%B8%8F_Voltar_ao_%C3%8Dndice-2b3137?style=for-the-badge" alt="Voltar ao Índice" />
  </a>
</div>

---

## 6. Checklist

- [ ] O áudio está em `.ogg`.
- [ ] Nomes de arquivos e pastas estão em minúsculo.
- [ ] `pack.mcmeta` está na raiz do pack.
- [ ] O `pack_format` corresponde à **sua** versão do Minecraft.
- [ ] `sounds.json` está em `assets/minecraft/sounds.json`.
- [ ] O caminho em `"name"` não inclui `.ogg`.
- [ ] Músicas longas usam `"stream": true`.
- [ ] O pack foi testado com `F3 + T`.
- [ ] O pack foi testado em um cliente **sem outros packs ativos** (isolado).
- [ ] O ZIP contém `pack.mcmeta` e `assets/` na raiz.
- [ ] Se há jogadores Bedrock via Geyser: o pack Bedrock está na pasta `packs` (ou foi convertido).
- [ ] Você tem direitos para distribuir as músicas.

<div align="left">
  <a href="#indice">
    <img src="https://img.shields.io/badge/%E2%AC%86%EF%B8%8F_Voltar_ao_%C3%8Dndice-2b3137?style=for-the-badge" alt="Voltar ao Índice" />
  </a>
</div>

---

## 7. Fontes confiáveis

- [Pack format – Minecraft Wiki][wiki-pack-format] (tabela oficial de `pack_format` para Resource Pack)
- [sounds.json – Minecraft Wiki][wiki-sounds-json] (referência do arquivo `sounds.json`)
- [Creating a resource pack – Minecraft Wiki][wiki-resource-pack] (guia completo de Resource Pack)
- [Using Resource Packs with Geyser – GeyserMC][geyser-packs] (como enviar packs Bedrock pelo Geyser)
- [Rainbow – GeyserMC][rainbow-docs] (conversor para conteúdo customizado)
- [Thunder – GeyserMC][thunder-docs] (conversor para packs que modificam assets vanilla)
- [Creating and Adding Custom Sounds – Microsoft Learn][mslearn-custom-sounds] (estrutura de sons no Bedrock)
- [OpenAudioMC – Documentação Oficial][openaudiomc-docs]
- [NoteBlockAPI – Modrinth][noteblockapi-modrinth]
- [OpenNoteBlockStudio][opennbs]

<div align="left">
  <a href="#indice">
    <img src="https://img.shields.io/badge/%E2%AC%86%EF%B8%8F_Voltar_ao_%C3%8Dndice-2b3137?style=for-the-badge" alt="Voltar ao Índice" />
  </a>
</div>

<!-- Links -->

[wiki-resource-pack]: https://minecraft.wiki/w/Tutorial:Creating_a_resource_pack
[wiki-sounds-json]: https://minecraft.wiki/w/Sounds.json
[wiki-pack-format]: https://minecraft.wiki/w/Pack_format
[geyser-packs]: https://geysermc.org/wiki/geyser/packs/
[rainbow-docs]: https://geysermc.org/wiki/other/rainbow/
[thunder-docs]: https://geysermc.org/wiki/other/thunder/
[mslearn-custom-sounds]: https://learn.microsoft.com/en-us/minecraft/creator/documents/addcustomsounds
[openaudiomc-docs]: https://help.openaudiomc.net/
[noteblockapi-modrinth]: https://modrinth.com/plugin/noteblockapi
[opennbs]: https://opennbs.org/
