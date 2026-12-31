# 👥 Jogadores — PeixudaSMP
Registro manual dos jogadores que passaram pelo servidor — perfis, relações, construções marcantes, conquistas e crônicas (lore).

## 📋 Lista de Jogadores
| Jogador | Status | Cargo | Entrada |
|---|---|---|---|
| <!-- [`Nome_Jogador`](Nome_Jogador/) --> | <!-- Ativo / Inativo --> | <!-- Membro --> | <!-- DD/MM/AAAA --> |

> **Dica:** Clique no nome do jogador para abrir o perfil completo dele.

## ➕ Como adicionar ou atualizar seu perfil

1. **Baixe o template:** Pegue o `.zip` mais recente do `template-jogador` na página de [Releases][link-releases] (ou copie a pasta [`template-jogador/`][link-template] aqui mesmo).
2. **Renomeie a pasta:** **Renomeie** a pasta `template-jogador` exatamente para o seu **nick no Minecraft** (respeitando maiúsculas, minúsculas e underlines).
   - Exemplo: `Jogadores/Nome_Jogador/`
3. **Preencha os arquivos:**
   - `README.md` — dados básicos, sobre mim, rede de relacionamento, projetos e prints em destaque.
   - `conquistas.md` — marcos e objetivos.
   - `cronicas.md` — linha do tempo de eventos e lore.
   - **Remova os campos** que não há como preencher (ex.: não existe ou não sabe).
4. **Prepare as imagens (`imagens/`):**
   - `skin-render.png` — deixe **sem fundo**. Use o [CraftY][link-crafty] para gerar:
     - **Export > "Picture | PNG"** selecionados
     - **"Made with crafty.gg"** desligado
     - Alinhe a skin do render com a última skin utilizada no jogo.
   - `skin-marcante.png` — substitua pela sua skin mais marcante.
   - `imagens/prints/` — adicione seus prints e apague o arquivo de exemplo (`25-12-2026_warmplace-template.jpg`).
5. **Envie sua página:**
   - **Pelo GitHub:** Abra um [Pull Request][link-pulls] com a sua pasta já renomeada dentro de `Jogadores/`.
   - **Pelo Discord:** Mande a pasta preenchida em `.zip` para que ela seja adicionada.

## 📁 Estrutura da pasta
```text
Jogadores/
├── README.md              # Este índice geral e tutorial
├── template-jogador/      # Modelo base (não edite diretamente no repositório)
└── Nome_Jogador/          # Pasta renomeada exatamente para o nick no Minecraft
    ├── README.md
    ├── conquistas.md
    ├── cronicas.md
    └── imagens/
        ├── skin-render.png
        ├── skin-marcante.png
        └── prints/
```

<!-- NÃO APAGUE ISSO! Links são gerenciados aqui -->
[link-releases]: https://github.com/Ainysecs/PeixudaSMP/releases
[link-template]: https://github.com/Ainysecs/PeixudaSMP/tree/main/Jogadores/template-jogador
[link-crafty]: https://crafty.gg/studio
[link-pulls]: https://github.com/Ainysecs/PeixudaSMP/pulls
