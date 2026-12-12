# PeixudaSMP - ServerOST
[![Voltar a Pagina Principal](https://img.shields.io/badge/⬅️_Voltar_a_Pagina_Principal-333333?style=for-the-badge)](..)

Pacote de trilhas sonoras, efeitos e áudios customizados
utilizados no servidor PeixudaSMP+.

## ESTRUTURA DE PASTAS

```text
ServerOST/
 ├── ambient/
 │    ├── nature/          -> Sons ambientes de natureza, biomas, etc
 │    ├── structure/       -> Sons de estruturas e locais específicos
 │    └── weather/         -> Sons ligados ao clima e atmosfera
 ├── boss/                 -> Músicas e temas de batalha
 ├── combat/               -> Trilhas e efeitos de combate geral
 ├── event/                -> Áudios de eventos especiais ou sazonais
 ├── item/                 -> Efeitos sonoros ligados a itens (customizados ou não)
 ├── lore/                 -> Áudios de narrativa, história ou diálogos
 ├── menu/                 -> Sons de menus e navegação geral
 ├── mob/                  -> Sons ligados a criaturas e entidades
 ├── records/
 │    ├── CustomDiscsSVC/  -> Áudios adicionados em discos neste plugin
 │    └── peyajCustomDisc/ -> Áudios adicionados em discos neste plugin
 └── ui/                   -> Efeitos sonoros de interface
```

## FORMATOS E PADRÕES

* **Formatos aceitos:** `.ogg` (padrão Minecraft/SVC) e `.wav` / `.mp3` (fonte)
* **Nomenclatura:** `tudo_em_minusculo_com_underline.<ext>` (sem acentos)
  * Modelo de origem:
    ```text
    <jogo/projeto>_<faixa>_<atualizacao/extra>.<ext>
    Ex.: doors_inside_the_estate_hollow_update.mp3
    ```
* **Qualidade:** preferencialmente Mono para sons 3D posicional
  e Stereo para trilhas de fundo / discos

> **OBS.:**
> O diretório `"records/"` se refere ao servidor do PeixudaSMP+
> Tudo é organizado e classificado com base no material original

## REGRAS DE CONTRIBUIÇÃO E USO

1. Mantenha a hierarquia original das pastas ao extrair ou editar.
2. Pastas atualmente vazias fazem parte da estrutura padrão e estão
   reservadas para futuras adições.
3. Ao adicionar novos arquivos no repositório, respeite a categoria
   correspondente e siga o padrão de nomenclatura acima.

---

Repositório Central PeixudaSMP+
