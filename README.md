# QuetzalMaps Integrado

**Atlas interativo • Pokédex • Planejador de combate • Editor de Save**

![Versão](https://img.shields.io/badge/vers%C3%A3o-1.0.0-16865c)
![Plataforma](https://img.shields.io/badge/plataforma-PC%20%26%20Mobile-2463a8)
![Idioma](https://img.shields.io/badge/idioma-PT--BR-16865c)
![Modo](https://img.shields.io/badge/modo-Offline-555555)

Ferramenta independente de fãs para **Pokémon Quetzal PT-BR Alpha 9 v1**, concebida para reunir exploração, consulta, planejamento e edição de saves em uma única interface HTML.

> **Versão 1.0.0 disponível!** Consulte o [portal oficial](https://ranieripj.github.io/QuetzalMaps/) ou a [Release v1.0.0](https://github.com/ranieripj/QuetzalMaps/releases/tag/v1.0.0).

## Downloads

| Arquivo | Tamanho |
| --- | ---: |
| [Kit de Uso — ZIP](https://github.com/ranieripj/QuetzalMaps/releases/download/v1.0.0/QuetzalMaps_Integrado_1.0.0_Kit_de_Uso.zip) | 39,42 MiB |
| [Manual visual — PDF](https://github.com/ranieripj/QuetzalMaps/releases/download/v1.0.0/QuetzalMaps_1.0.0_Manual_Visual_PC_e_Mobile.pdf) | 3,93 MiB |
| [Manual completo — TXT](https://github.com/ranieripj/QuetzalMaps/releases/download/v1.0.0/LEIA-ME_QUETZALMAPS_1.0.0_MANUAL_COMPLETO.txt) | 71 KiB |
| [Manifesto SHA-256](https://github.com/ranieripj/QuetzalMaps/releases/download/v1.0.0/SHA256SUMS.txt) | 335 bytes |

Extraia o kit e abra o HTML no navegador. A ferramenta funciona offline; a execução diretamente no portal ainda não está disponível.

## Funcionalidades

| Módulo | Recursos |
| --- | --- |
| Atlas | Mapas, passagens, encontros selvagens, itens, lojas e treinadores |
| Pokédex e Pokédex+ | Espécies, formas, atributos, habilidades, evoluções e golpes |
| Combate | Planejamento de equipes, tipos, efetividade e estimativa de dano |
| Editor de Save | Equipe, caixas do PC, mochila, dinheiro, Pokédex, perfil e campanha |
| Ferramentas avançadas | Tutor, acompanhamento de lendários, comparação e validação de saves |

A versão 1.0.0 reúne 1.175 mapas, 1.528 registros de espécies/formas e 839 golpes, conforme o inventário técnico do projeto.

## Conheça o QuetzalMaps por dentro

Capturas reais da versão 1.0.0. As telas do Editor utilizam um save de referência para demonstração, sem disponibilizar o arquivo de save.

### Computador

**Atlas interativo — exploração, mapas e encontros**

[![Atlas no computador](GALERIA/atlas_pc_miniatura.png)](GALERIA/atlas_pc_miniatura.png)

**Pokédex avançada — consulta e filtros**

[![Pokédex avançada no computador](GALERIA/pokedex_pc.png)](GALERIA/pokedex_pc.png)

**Editor de Save — caixas do PC e mochila**

| Caixas do PC | Mochila |
| --- | --- |
| [![Caixas do PC](GALERIA/editor_pc_caixas.png)](GALERIA/editor_pc_caixas.png) | [![Mochila](GALERIA/editor_pc_mochila.png)](GALERIA/editor_pc_mochila.png) |

### Mobile

| Atlas | Pokédex | Perfil e campanha |
| :---: | :---: | :---: |
| <img src="GALERIA/atlas_mobile_miniatura.png" width="220" alt="Atlas mobile"> | <img src="GALERIA/pokedex_mobile_miniatura.png" width="220" alt="Pokédex mobile"> | <img src="GALERIA/editor_mobile_perfil.png" width="220" alt="Editor de perfil mobile"> |

As capturas mobile foram obtidas com uma tela emulada no Chromium. Clique nas imagens de PC ou abra os arquivos da [galeria completa](GALERIA/) para visualizar os detalhes.

## Como utilizar

1. Baixe o [Kit de Uso v1.0.0](https://github.com/ranieripj/QuetzalMaps/releases/download/v1.0.0/QuetzalMaps_Integrado_1.0.0_Kit_de_Uso.zip).
2. Extraia o ZIP e abra o HTML integrado em um navegador compatível.
3. Navegue pelo Atlas ou pela Pokédex sem precisar importar um save.
4. Para editar, importe uma **cópia** do seu arquivo .sav.
5. Confira as alterações na prévia, exporte para um novo arquivo e teste no emulador.

No computador, use mouse e teclado. No celular, utilize os controles por toque. A compatibilidade mobile foi avaliada em navegador com tela emulada; não há garantia de funcionamento em todos os dispositivos.

## Documentação

- [Notas de lançamento v1.0.0](docs/RELEASE_v1.0.0.md)

- [Guia rápido de utilização — PC e Mobile](docs/GUIA_RAPIDO.md)
- [Portal oficial](https://ranieripj.github.io/QuetzalMaps/)

- [Manual visual PC e Mobile (PDF)](https://github.com/ranieripj/QuetzalMaps/releases/download/v1.0.0/QuetzalMaps_1.0.0_Manual_Visual_PC_e_Mobile.pdf)
- [Manual completo (TXT)](https://github.com/ranieripj/QuetzalMaps/releases/download/v1.0.0/LEIA-ME_QUETZALMAPS_1.0.0_MANUAL_COMPLETO.txt)
- [Notas da versão](docs/VERSAO_1.0.0.md)
- [Segurança e privacidade](docs/SEGURANCA.md)

## Fluxo seguro de utilização

```mermaid
flowchart LR
  A[Atlas e Pokédex] --> B[Consulta e planejamento]
  C[Cópia do save] --> D[Editor] --> E[Prévia e validação] --> F[Novo save]
```

## Segurança e limitações

O editor é destinado à versão de ROM indicada. Outros builds podem utilizar estruturas incompatíveis. Preserve sempre o save original e teste a cópia exportada. Algumas tabelas de encontros e destinos permanecem provisórias; a simulação de combate é estimativa e não reproduz todas as mecânicas do jogo.

## Projeto independente

QuetzalMaps não é afiliado, patrocinado ou endossado pelos titulares de Pokémon ou pelos desenvolvedores de Pokémon Quetzal. Marcas, personagens e recursos de terceiros pertencem aos respectivos titulares. Nenhuma ROM ou save pessoal integra o kit de uso. A redistribuição de recursos extraídos do jogo depende da revisão dos direitos e permissões aplicáveis.

Desenvolvimento: **RaNiMuCo1929Pasi**  
Versão oficial do projeto: **1.0.0 — 05/12/2026**

*Só quem se arrisca merece viver o extraordinário.*
