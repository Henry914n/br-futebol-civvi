# 🇧🇷 Brasileirão — Clubes Brasileiros para Civilization VI

Projeto de modding de **Sid Meier's Civilization VI** que transforma 20 civilizações e seus líderes em clubes e ídolos do futebol brasileiro.

## 📸 Screenshots

![Tela de vitória](01-tela-de-vitoria.png)
![Loading screen](02-loading-screen-botafogo.png)

## ⚽ Clubes

| Civilização original | Clube | Líder/ídolo |
|---|---|---|
| America | Botafogo | Garrincha |
| Arabia | Flamengo | Zico |
| Aztec | Corinthians | Sócrates |
| Brazil | Palmeiras | Ademir da Guia |
| China | São Paulo | Rogério Ceni |
| Egypt | Fluminense | Fred |
| England | Vasco | Roberto Dinamite |
| France | Cruzeiro | Tostão |
| Germany | América-MG | Fred |
| Greece | Atlético-MG | Reinaldo |
| India | Grêmio | Renato Gaúcho |
| Japan | Internacional | Falcão |
| Kongo | Bahia | Bobô |
| Norway | Athletico-PR | Fernandinho |
| Rome | Coritiba | Alex |
| Russia | Fortaleza | Tinga |
| Scythia | Vitória | Bebeto |
| Spain | Ceará | Sérgio Alves |
| Sumeria | Remo | Quarentinha |
| Australia | Sport | Diego Souza |

## 🛠️ Tecnologias

- SQL — banco de dados do Civ VI
- XML — ícones e configurações
- Lua — interface
- DDS — escudos e artes
- ModInfo / Modding Framework
- Blender + CivNexus6 — investigação de assets 3D

## 🔧 O que foi implementado

- 20 clubes brasileiros substituindo civilizações vanilla.
- Nomes de civilizações, adjetivos e descrições personalizados.
- 20 líderes associados a ídolos dos clubes.
- Escudos em múltiplas resoluções.
- Cores individuais dos clubes.
- Habilidades com nomes temáticos.
- Loading screens personalizadas.
- Ícones de clubes na interface.
- Investigação e teste do pequeno ícone da Diplomacy Ribbon.
- Pipeline incremental de versões e debugging por logs.

## 🧠 Principais desafios

### FrontEnd x Gameplay

O Civ VI possui contextos/bancos diferentes para configuração e gameplay. Nem toda tabela disponível em um contexto existe no outro. O projeto precisou separar cuidadosamente alterações de `Players`, `Civilizations`, `Leaders`, localização e gameplay.

### Ícones

Os escudos são registrados através de `IconTextureAtlases` e `IconDefinitions`, com diferentes tamanhos de DDS.

Exemplo:

```xml
<IconTextureAtlases>
    <Row Name="ICON_ATLAS_BRCLUB_BOTAFOGO"
         IconSize="45"
         IconsPerRow="1"
         IconsPerColumn="1"
         Filename="BRCLUB_BOTAFOGO_45.dds"/>
</IconTextureAtlases>

<IconDefinitions>
    <Row Name="ICON_BRCLUB_BOTAFOGO"
         Atlas="ICON_ATLAS_BRCLUB_BOTAFOGO"
         Index="0"/>
</IconDefinitions>
```

### Diplomacy Ribbon

A investigação da interface mostrou o fluxo:

```text
DiplomacyRibbon
      ↓
LeaderIcon
      ↓
UpdateIcon(...)
      ↓
Portrait:SetIcon(...)
```

O teste do Botafogo confirmou que era possível trabalhar com o identificador de líder para alterar o pequeno ícone exibido durante a partida.

### Loading Screens

Foram necessários testes de `LoadingInfo`, identificadores internos de líderes e formatos de DDS. Um dos problemas descobertos foi a diferença entre nomes exibidos e identificadores internos, como `LEADER_T_ROOSEVELT`.

### Debugging

O desenvolvimento foi incremental:

```text
V1 → V2 → V3 → ... → V17 → V18 → V19
```

Cada versão isolava uma alteração para evitar regressões e os logs do Civ VI eram usados para localizar erros de SQL, Foreign Keys, Lua, assets e ModInfo.

## 📈 Evolução

Duas séries de versões: **v** (clubes, nomes, loading screens) e **V** (ícones e identidade dos líderes). Detalhes no [CHANGELOG](CHANGELOG.md).

- **v26:** base estável de escudos e cores.
- **v27:** habilidades e testes do Botafogo.
- **v29–v38:** desenvolvimento das loading screens.
- **v38:** correção definitiva dos nomes das civilizações.
- **V17:** teste bem-sucedido do escudo do Botafogo no pequeno ícone de líder.
- **V18:** evolução do sistema de identidade dos líderes.
- **V19:** tentativa de corrigir nomes dos líderes na configuração multiplayer.

## 🚧 Limitações conhecidas

- **Textos das loading screens:** em alguns clubes o texto de descrição ainda é o do líder original. No Botafogo, por exemplo, o título já mostra Garrincha, mas o corpo do texto ainda cita Theodore Roosevelt ("Império Americano", Corolário de Roosevelt etc.).
- **Líderes no multiplayer:** a apresentação dos nomes na configuração multiplayer ainda não está correta (ver V19).
- **Screenshots pendentes:** seleção de civilização, mapa em jogo, Diplomacy Ribbon e multiplayer.

## 🚀 Próximos passos

- Corrigir definitivamente a apresentação dos líderes no multiplayer.
- Substituir os textos de loading screen que ainda citam o líder original.
- Padronizar nomes em todas as telas.
- Criar líderes 3D personalizados, começando por Garrincha.
- Investigar estádios temáticos.
- Criar rivalidades entre clubes.
- Melhorar diplomacia e telas de vitória.
- Publicar uma versão estável na Steam Workshop.

## 📚 Aprendizados

O projeto envolve banco de dados relacional, SQL, XML, Lua, gerenciamento de assets, UI, debugging por logs, testes incrementais e modding de um jogo complexo.

## ⚠️ Aviso

Projeto de fã, sem vínculo oficial com Firaxis Games, 2K ou os clubes representados.

## 👤 Autor

**Adriel** — projeto pessoal de estudo e modding.
