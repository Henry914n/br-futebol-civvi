# Arquitetura técnica

## Contextos do Civilization VI

O mod trabalha com diferentes contextos:

- **FrontEnd / Configuration:** seleção e configuração da partida.
- **Gameplay:** conteúdo usado durante a partida.
- **Localization:** textos da interface.
- **UI:** scripts da interface.
- **Art:** modelos, texturas e outros assets.

Uma das principais lições do projeto foi não assumir que uma tabela ou referência disponível em um contexto também existe em outro.

## Sistema de ícones

Os escudos usam `IconTextureAtlases` e `IconDefinitions`.

Cada tamanho de textura é registrado separadamente e o `IconDefinition` aponta para o atlas correspondente.

## Loading screens

As telas utilizam `LoadingInfo` e assets DDS associados aos líderes/civilizações.

## Debugging

Cada alteração foi isolada em versões numeradas. Uma versão estável era preservada antes de cada experimento. Isso permitiu identificar regressões sem perder a base funcional.

## Pipeline futuro de líderes 3D

A ideia para os próximos testes é:

```text
Modelo base do líder
        ↓
CivNexus6
        ↓
Blender
        ↓
malha adaptada ao skeleton existente
        ↓
CivNexus6
        ↓
assets do Civ VI
```

O primeiro objetivo será investigar um modelo de Garrincha que reutilize animações existentes do jogo.
