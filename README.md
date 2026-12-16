# CLASSIC-X2 — correção Avengers R6.2

[Baixar Classic-X2-Correcao-Avengers-R6-2.zip](Classic-X2-Correcao-Avengers-R6-2.zip)

Preparada com os arquivos atuais enviados pelo usuário. Corrige as referências ao enum inexistente AvengersCharacters e mantém a capa no molde por dados, sem criar um enum novo.

## Instalar agora

1. Feche o Unity.
2. Extraia o ZIP R6.2 na raiz do projeto, onde ficam Assets, Packages e ProjectSettings, substituindo os três scripts incluídos.
3. Abra o Unity e aguarde compilar. Depois selecione Avengers-Command no gerenciador de capas e use no torneio. Se ainda não importou a capa, use o ZIP abaixo pelo botão Importar ZIP de capa.

Este ZIP de correção deve ser extraído na raiz, não pelo importador de capas. Os .meta existentes são preservados. PaletaDeCores.cs ficou idêntico ao recebido e não é substituído.

## Capa por dados

[Baixar Capa-Avengers-Command-X2.zip](Capa-Avengers-Command-X2.zip) · [Instruções da capa](AVENGERS-COMMAND.md)

A implementação específica anterior permanece inativa para compatibilidade das chamadas já existentes. As próximas capas usam somente sua pasta privada de dados e artes; não precisam copiar scripts, alterar o enum ou modificar o motor. A exclusão pelo gerenciador remove os dados privados.

Verificações externas: compilação de 139 scripts contra bibliotecas Unity 6000.4.11f1 sem erros; 15 verificações de compatibilidade; comparação pontual dos arquivos recebidos. Sem execução do Unity Editor/Play neste ambiente. Instruções, limites e manifesto dentro do ZIP.

## Base e versões anteriores

[R6.1 — sincronização da base do molde](Classic-X2-Correcao-Molde-R6-1.zip) · [R7 — bibliotecas elementais](Classic-X2-Bibliotecas-Elementais-R7.zip) · [Kit do molde](Kit-Capas-X2-v1.zip)

Se R6.1 já está instalada, aplique agora apenas R6.2. Os pacotes anteriores continuam disponíveis para recuperação e referência.
