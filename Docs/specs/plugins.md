# Plugins do Servidor
[![Voltar a Pagina Principal](https://img.shields.io/badge/⬅️_Voltar_a_Pagina_Principal-333333?style=for-the-badge)](..)

Regras técnicas, de segurança e padronização para a gestão de plugins no **PeixudaSMP+**.

## Gestão e Armazenamento
Diferente dos áudios e packs, os arquivos `.jar` dos plugins **não ficam hospedados diretamente** neste repositório por questões de tamanho e gestão (um pouco de QoL também).
1. **Referência central:** O catálogo serve para a equipe saber exatamente o que está rodando no servidor e onde baixar a versão atualizada.
2. **Configurações (Opcional):** Caso algum plugin tenha arquivos `.yml` ou traduções customizadas importantes para backup, eles ficarão organizados em subpastas com o nome exato do plugin.

## Prioridade de Fontes para Plugins
Ao buscar ou atualizar plugins para o servidor, siga esta ordem de prioridade para garantir a segurança, compatibilidade e facilidade de atualização:
1. **Modrinth** — *Preferencial. Moderno, seguro e fácil de rastrear versões.*
2. **Hangar (PaperMC)** — *Oficial do Paper, alta confiabilidade.*
3. **GitHub Releases** — *Direto da fonte. Ótimo para hotfixes e builds recentes.*
4. **Site Oficial** — *Plugins pagos ou sistemas proprietários.*
5. **SpigotMC** — *Para plugins clássicos/legados que não estão nas plataformas acima.*
6. **CurseForge** — *Apenas se o autor distribuir exclusivamente por lá.*

> **Regra de segurança:** NUNCA baixe `.jar` de fóruns aleatórios, vídeos do YouTube ou links reupados por terceiros.
> 
> **ATENÇÃO:** EVITE utilizar o CurseForge e SpigotMC como fontes, o workflow [`link-check.yml`](../../.github/workflows/link-check.yml) não consegue verificar eles (403 Forbidden).

## Sistema de Associação de Links
Para manter a tabela bonita e facilitar futuras manutenções, **não colocamos a URL gigante direto na tabela**. Nós usamos um sistema de atalhos (Links de Associação).

> **Por que fazer assim?** Se o site do plugin mudar de endereço no futuro, você só precisa alterar a URL na listinha do final do README, e a tabela inteira se atualiza sozinha.
> 
> **OBS.:** O link oficial DEVE sempre direcionar para a página PRINCIPAL (Overview) do plugin, nunca para um arquivo .jar ou aba de versões específicas. Motivo: evitar possíveis quebras de links.
