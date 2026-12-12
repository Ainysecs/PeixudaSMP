# 🎵 Como adicionar uma música ou obra nova
[![Voltar a Pagina Principal](https://img.shields.io/badge/⬅️_Voltar_a_Pagina_Principal-333333?style=for-the-badge)](..)

Este guia é destinado à equipe para atualizar o catálogo do **ServerOST** de forma organizada.
> ⚠️ **Antes de começar:** Certifique-se de que os arquivos de áudio estão no formato e na nomenclatura correta. Leia as **[Regras Técnicas de Áudio (Specs)](../Docs//specs/ServerOST.md)**.

## 1. Adicionar a nova obra (se for uma nova pasta)
Se a música for de uma nova coleção/obra:
1. Crie a pasta dentro de `ServerOST/` (ex.: `ServerOST/nova_obra/`).
2. Crie um `README.md` dentro dessa pasta com a tabela de faixas.
3. No `ServerOST/README.md` principal, adicione uma nova linha na tabela **Catálogos por Obra** com a quantidade de faixas e o link para o novo `README.md`.

## 2. Adicionar a faixa no catálogo da obra
1. Abra o `README.md` da obra correspondente (ex.: `ServerOST/doors/README.md`).
2. Adicione a nova linha na tabela contendo: nome do arquivo, nome da música, duração e autor original.
3. **Importante:** Atualize a contagem total de faixas na coluna **Quantidade** da tabela principal do [`ServerOST`](../ServerOST/README.md).

## 3. Atualizar e commitar
- Faça o commit e envie o Pull Request.
