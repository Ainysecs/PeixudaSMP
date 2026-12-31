<a id="top"></a>
# 🐠 PeixudaSMP+
[![Baixar Assets][badge-releases]][link-releases]
[![Criar um Issue!][badge-issue]][link-issue]
[![Fazer um Pull Request][badge-pullreq]][link-pullreq]

Repositório central de recursos, catálogos e documentação do **PeixudaSMP+** — fonte de consulta e distribuição de pacotes para a equipe e jogadores, sem integração direta com o servidor.

---

## ❤️ Estrutura do Repositório

| Diretório | Conteúdo | Status |
| :--- | :--- | :---: |
| **[`DataPack`](./DataPack)** | Receitas customizadas, loot tables e funções do mundo. | `🔴 Vazio` |
| **[`Docs`](./Docs)** | Padrões de pacotes, regras, acesso e referências do projeto. | `🟢 Ativo` |
| **[`Jogadores`](./Jogadores)** | Perfil dos players que já passaram por aqui | `🟡 Planejado` |
| **[`Plugins`](./Plugins)** | Lista de plugins, funções, status e links para download. | `🟢 Ativo` |
| **[`ResourcePack`](./ResourcePack)** | Texturas, modelos 3D, fontes e UI (pode incluir itens do `ServerOST`). | `🔴 Vazio` |
| **[`ServerOST`](./ServerOST)** | Trilhas, efeitos e faixas usadas por aqui. | `🟢 Ativo` |

---

<details>
<summary><b>★ Guia Rápido: DataPack vs ResourcePack (Clique para expandir)</b></summary>
<br>

### ⚙️ DataPack
* **Onde roda:** No **Servidor** (pasta `datapacks` do mundo).
* **O que faz:** Altera mecânicas, regras, receitas, comandos customizados e geração/estruturas.
* **Download do jogador:** Não precisa baixar; o servidor aplica automaticamente.

### 🎨 ResourcePack
* **Onde roda:** No **Cliente** (pasta `resourcepacks` do jogador) ou forçado pelo servidor.
* **O que faz:** Altera texturas, modelos 3D, fontes, interface e **sons**.
* **Download do jogador:** Sim (quando exigido/forçado, o cliente baixa ao conectar).

</details>

---

## 📂 Como baixar os arquivos

* **Pacotes de áudio e releases (`.zip`):** Baixe diretamente na página de [Releases][link-releases].
* **Repositório, guias e catálogos:** Clone o projeto pelo terminal para ter a estrutura e a documentação local (arquivos `.jar` de plugins não ficam hospedados aqui):

```bash
git clone https://github.com/Ainysecs/PeixudaSMP.git
```

> ⓘ **Dica:** Para pegar apenas um arquivo específico pelo navegador, abra o arquivo no GitHub, clique em `...` no canto superior direito e escolha **Download**.

---

## 🌐 Comunidade, Suporte e Créditos

Precisa de ajuda com os pacotes, quer enviar uma sugestão ou relatar um problema? Abra um Issue usando o template adequado.
Além disso, veja quem fez as trilhas, sons e ferramentas usadas no servidor em [CREDITS.md](CREDITS.md).

---

[![Voltar ao Topo](https://img.shields.io/badge/⬆️_Voltar_ao_Topo-333333?style=for-the-badge)](#top)

[badge-releases]: https://img.shields.io/badge/-%F0%9F%93%A6_Baixar_Releases-CD001A?style=for-the-badge
[link-releases]: https://github.com/Ainysecs/PeixudaSMP/releases
[badge-issue]: https://img.shields.io/badge/-%F0%9F%93%A9_Criar_um_Issue-1f6feb?style=for-the-badge
[link-issue]: https://github.com/Ainysecs/PeixudaSMP/issues
[badge-pullreq]: https://img.shields.io/badge/-%F0%9F%94%80_Fazer_um_Pull_Request-8250df?style=for-the-badge
[link-pullreq]: https://github.com/Ainysecs/PeixudaSMP/pulls
