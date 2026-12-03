<a id="top"></a>
# 🐠 PeixudaSMP+
[![Solicitar Acesso](https://img.shields.io/badge/GitHub-Solicitar_Acesso-2ea44f?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Ainysecs/PeixudaSMP/issues/new?template=solicita%C3%A7%C3%A3o-de-acesso.md)

Bem-vindo(a) ao repositório de assets e arquivos do **PeixudaSMP+**! 

Este espaço funciona como um "banco de dados" central para armazenar, organizar e versionar todos os recursos externos utilizados no servidor. Ele **NÃO** é integrado diretamente ao servidor em tempo real, mas serve como fonte de download para a administração.

---

## 📦 Estrutura do Repositório

Aqui você encontra os arquivos organizados por categorias para facilitar a busca e o download.

| Diretório | O que é? | Exemplos de Conteúdo | Status |
| :--- | :--- | :--- | :---: |
| `ServerOST` | Áudios brutos (.ogg/.mp3) | Músicas de fundo, jingles de boss, sons ambientes. | `🟢 Ativo` |
| `Datapack` | Lógica e mecânica (Server-side) | Receitas customizadas, loot tables, funções avançadas. | `🟡 Planejado` |
| `Resource Pack` | Visual e Áudio (Client-side) | Texturas, modelos 3D, fontes, UI (isso PODE incluir os sons do `ServerOST`). | `🔴 Vazio` |

---

## 🧠 Guia Rápido: Datapack vs Resource Pack

Para evitar confusões na hora de subir arquivos, use estas regras como base:

### ⚙️ Datapack
*   **Onde roda:** Fica no **Servidor** (pasta `datapacks` do mundo).
*   **O que faz:** Altera as regras do jogo, mecânicas, cria novas receitas, comandos customizados e gerencia estruturas.
*   **O jogador precisa baixar?** Não. É automático para quem entra no servidor.

### 🎨 Resource Pack
*   **Onde roda:** Fica no **Cliente** (pasta `resourcepacks` do jogador) ou é forçado pelo servidor.
*   **O que faz:** Altera texturas de blocos, itens, modelos, fontes e **sons**.
*   **O jogador precisa baixar?** Sim (geralmente). Se for forçado pelo servidor, o launcher baixa automaticamente ao entrar.

---

## 🎵 Sobre a pasta `ServerOST`

Esta pasta armazena os arquivos de áudio **brutos** (os arquivos originais antes de serem compilados).

*   **Formato dos arquivos:** `.ogg` (altamente recomendado para Minecraft, pois é o formato nativo e mais leve) ou `.mp3`.
*   **Como usar:** Estes arquivos não vão direto para o servidor. Eles devem ser baixados daqui e inseridos dentro da estrutura de pastas de um **Resource Pack** para que o jogo possa reproduzi-los.

---

## 🛠️ Como baixar os arquivos

Para ter acesso a todos os recursos de uma vez, você pode clonar o repositório para o seu computador:

1. Abra o seu terminal.
2. Clone o repositório:
```bash
git clone https://github.com/Ainysecs/PeixudaSMP.git
```

> 💡 Dica: Se você só quer um arquivo específico, pode navegar pelo site do GitHub e clicar no `...` no canto direito do arquivo desejado e depois em `Download`.

---

## 💬 Comunidade e Suporte

Precisa de ajuda com os arquivos, quer sugerir algo ou tirar dúvidas? Fale diretamente com um dos colaboradores do projeto ou solicite o acesso ao servidor no Discord por meio de um Issue!

---

## 🔮 Diretórios Futuros (Ideias)

Caso seja viável, poderá ser adicionado algumas destas pastas:

* **Plugins** - Arquivos .yml, .json (etc) de configuração de plugins.
* **Mapas** - Backups de construções ou o mundo em si.
* **Documento** - Guias de lore/desafios, regras do servidor e manuais.

[![Voltar ao Topo](https://img.shields.io/badge/⬆️_Voltar_ao_Topo-333333?style=for-the-badge)](#top)
