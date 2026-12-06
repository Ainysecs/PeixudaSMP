<a id="top"></a>
# 🐠 PeixudaSMP+
[![Baixar Assets][badge-releases]][link-releases]
[![Criar um Issue!][badge-issue]][link-issue]
[![Fazer um Pull Request][badge-pullreq]][link-pullreq]

Bem-vindo(a) ao repositório de assets e arquivos do **PeixudaSMP+**! 

Este espaço funciona como um "banco de dados" central para armazenar, organizar e versionar todos os recursos externos utilizados no servidor. Ele **NÃO** é integrado diretamente ao servidor em tempo real, mas serve como fonte de download para a administração.

---

## 📦 Estrutura do Repositório

Aqui você encontra os arquivos organizados por categorias para facilitar a busca e o download.

| Diretório | O que é? | Exemplos de Conteúdo | Status |
| :--- | :--- | :--- | :---: |
| **[`ServerOST`](./ServerOST)** | Catálogo de Áudio | Lista de músicas e efeitos. Arquivos via Releases. | `🟢 Ativo` |
| **[`Plugins`](./Plugins)** | Lista de plugins e links oficiais | Plugins diversos. | `🟢 Ativo` |
| **[`DataPack`](./DataPack)** | Lógica e mecânica (Server-side) | Receitas customizadas, loot tables, funções avançadas. | `🟡 Planejado` |
| **[`ResourcePack`](./ResourcePack)** | Visual e Áudio (Client-side) | Texturas, modelos 3D, fontes, UI (isso PODE incluir itens do `ServerOST`). | `🟡 Planejado` |

---

## 🧠 Guia Rápido: DataPack vs ResourcePack

Para evitar confusões na hora de subir arquivos, use estas regras como base:

### ⚙️ DataPack
*   **Onde roda:** Fica no **Servidor** (pasta `datapacks` do mundo).
*   **O que faz:** Altera as regras do jogo, mecânicas, cria novas receitas, comandos customizados e gerencia estruturas.
*   **O jogador precisa baixar?** Não. É automático para quem entra no servidor.

### 🎨 ResourcePack
*   **Onde roda:** Fica no **Cliente** (pasta `resourcepacks` do jogador) ou é forçado pelo servidor.
*   **O que faz:** Altera texturas de blocos, itens, modelos, fontes e **sons**.
*   **O jogador precisa baixar?** Sim (geralmente). Se for forçado pelo servidor, o launcher baixa automaticamente ao entrar.

---

## 📂 Catálogos e Recursos Internos

Como o acervo do servidor é dividido por categorias e cresce constantemente, **todos os detalhes (listas completas, contextos e instruções específicas)** ficam nos catálogos internos de cada pasta:

* 👉 **[Clique aqui para acessar o Catálogo de Áudio (`ServerOST`)](./ServerOST/README.md)** — Músicas de fundo, efeitos sonoros, jingles, etc.
* 👉 **[Clique aqui para acessar o Catálogo de Plugins (`Plugins`)](./Plugins/README.md)** — Lista de plugins ativos no servidor, funções e links oficiais.

*(Novos catálogos serão adicionados aqui conforme forem ativados).*

---

## 🛠️ Como baixar os arquivos

Para ter acesso a todos os recursos de uma vez, você pode clonar o repositório para o seu computador:

1. Abra o seu terminal.
2. Clone o repositório:

```bash
git clone https://github.com/Ainysecs/PeixudaSMP.git
```

> 💡 Dica: Se você só quer um arquivo específico, pode navegar pelo site do GitHub e clicar no `...` no canto direito do arquivo desejado e depois em `Download` (ou ir nas Releases)

---

## 💬 Comunidade e Suporte

Precisa de ajuda com os arquivos, quer sugerir algo ou tirar dúvidas? Fale diretamente com um dos colaboradores do projeto. Para solicitar acesso ao servidor, abra uma Issue de Solicitação de Acesso.

---

## 🔮 Diretórios Futuros (Ideias)

Caso seja viável, poderão ser adicionadas algumas destas pastas...

* **Mapas** - Backups de construções ou o mundo em si.
* **Documento** - Guias de lore/desafios, regras do servidor e manuais.

[![Voltar ao Topo](https://img.shields.io/badge/⬆️_Voltar_ao_Topo-333333?style=for-the-badge)](#top)

[badge-releases]: https://img.shields.io/badge/GitHub-Baixar_Releases-CD001A?style=for-the-badge&logo=github&logoColor=white
[link-releases]: https://github.com/Ainysecs/PeixudaSMP/releases

[badge-issue]: https://img.shields.io/badge/GitHub-Criar_Uma_Issue-1f6feb?style=for-the-badge&logo=github&logoColor=white
[link-issue]: https://github.com/Ainysecs/PeixudaSMP/issues

[badge-pullreq]: https://img.shields.io/badge/GitHub-Fazer_Um_Pull_Request-8250df?style=for-the-badge&logo=github&logoColor=white
[link-pullreq]: https://github.com/Ainysecs/PeixudaSMP/pulls
