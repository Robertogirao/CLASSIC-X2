# CLASSIC-X2 R9 — Enquadramento dos quadros especiais

Corrige a estrutura antiga de WATER/FIRE para o mesmo molde horizontal X2 usado nos normais: 26,2 × 12,969 unidades. O Play estava enquadrando uma arena mais estreita, produzindo a diferença mostrada nas imagens. O ICE já estava nessas dimensões e permanece intacto na base testada.

## Instalar

1. **Salve suas alterações nas cenas**, especialmente FIRE/WATER, e feche o Unity.
2. Extraia `Classic-X2-Enquadramento-Especiais-R9.zip` na raiz do CLASSIC-X2, onde ficam Assets, Packages e ProjectSettings. É ZIP comum: não use Import Unity Package nem o importador de capas.
3. Reabra o projeto e aguarde a compilação. O ajuste será executado uma vez no Editor, fora do Play.
4. Se houver uma cena aberta com alterações pendentes, o ajuste aguardará que ela seja salva. Use **Pistas > Elementos > Ajustar enquadramento X2 dos especiais > Aplicar enquadramento**.
5. O painel informa quantas cenas foram conferidas/alteradas e oferece **Mostrar backup das cenas**.

Requer o CLASSIC-X2 com o layout R5 e a estrutura de bibliotecas de elementos existente. Não aplicar ao projeto original de bolinhas pequenas. Nenhum script anterior precisa ser substituído: os arquivos novos ficam em Editor/AtualizacaoElementaisX2R9.

## O que é ajustado

- Paredes da moldura, fundo e enquadramento da câmera, com as dimensões X2.
- Suporte da largada junto ao novo topo. A formação automática existente continua centralizando as fileiras, inclusive quando incompletas.
- A base inferior permanece no mesmo local, preservando a posição das rampas e das chegadas editadas.
- A chegada padrão só acompanha a largura se ainda for um gatilho ativo, centralizado e cobrindo toda a arena antiga. Sua posição, altura, condição de classificação e demais propriedades ficam preservadas.
- Chegadas estreitas, deslocadas, inclinadas, desativadas ou já suficientemente largas não são redimensionadas. Os demais sensores de chegada e retorno não são alterados.
- Quando uma arena escalonada precisaria de um teto explícito para impedir o retorno ao limite legado no Play, é acrescentado um teto invisível de contenção na borda correta. Não cria sensores ou obstáculos de corrida.

As cenas são ajustadas por campos nos arquivos atuais do seu projeto. **O ZIP não contém cenas inteiras**, evitando substituir suas peças e alterações manuais por versões antigas. É feito backup antes de qualquer gravação; falhas durante a aplicação restauram os bytes anteriores.

São conferidas cenas na pasta Quadros Especiais e cenas registradas nos catálogos elementais, incluindo cópias de quadros. A água experimental e as cenas normais são excluídas. Cópias futuras feitas pela Oficina a partir dos exemplos corrigidos herdam a estrutura X2. O menu pode ser usado novamente para conferir outros quadros importados.

Não são alterados os scripts de WATER/FIRE/ICE, parâmetros ambientais, movimentos das peças, tamanho das bolinhas, Classic, Second Chance, planejador, classificação, ranking, temas, roleta, áudio ou Recorder. Nenhuma nova mecânica foi implementada nesta correção.

## Backup e restauração

O backup real das cenas do seu projeto e dos .meta fica em:

`Backups/CLASSIC-X2-Especiais-R9/Cenas-antes-R9-<data>.zip`

O recibo da aplicação fica em `ProjectSettings/ZappyClassicX2-Especiais-R9.json` e evita reaplicações automáticas. Uma execução manual sem mudanças mantém a referência ao backup anterior.

Para reverter: feche o Unity, faça cópia das cenas caso tenham sido editadas depois, remova a pasta nova Editor/AtualizacaoElementaisX2R9 e seu .meta, restaure o ZIP de backup e retire o recibo R9. Não restaure um backup antigo sobre peças alteradas posteriormente sem comparar. O projeto original permanece separado, conforme a organização adotada.

## Testes realizados

**Externos ao Unity Editor:**

- Compilação de 148 scripts contra as bibliotecas Unity 6000.4.11f1: sem erros.
- Patch real em WATER/FIRE/ICE e casos adicionais: reaplicação idempotente, preservação de CRLF, sensores personalizados, prefabs de peças, teto existente e arena movida/escalonada. Duas estruturas incompatíveis foram rejeitadas com segurança. 39 verificações.
- Validação independente: 3.318 verificações; 885 documentos do YAML mantidos integralmente; somente campos da estrutura permitidos foram alterados.
- Código real de grade/layout: 66.192 verificações, 1.200 formações de 1–100 participantes e 96 viewports; mesmas proporções dos normais em quatro resoluções e duas alturas de ranking, sem deformar círculos.
- Todos os scripts anteriores permaneceram byte a byte iguais. Nenhuma cena normal foi incluída na atualização.

**Não executados:** importação/aplicação nativa no Editor, Play, física real, Recorder ou capturas reais do Unity. Não há Unity Editor executável neste ambiente. Os testes externos comprovam cálculos e preservação dos arquivos, não o resultado visual nativo.

## Conferir no Unity

1. Verifique o Console após a instalação e o resultado no painel do ajuste.
2. Abra o FIRE já editado e confirme que suas peças, rampas, movimentos e sensores continuam no lugar.
3. Execute Play e compare com um normal em **1920×1080 ou outra resolução idêntica**. Compare pela aba Game: a aba Scene possui zoom independente.
4. Teste WATER e ICE; teste também uma cópia registrada na biblioteca.
5. Confira a formação com 5, 20, 50 e 100 bolinhas e a centralização com quantidades menores.
6. Confira chegada, retorno, eventos, sequência do torneio e um trecho gravado.

O enquadramento continua respeitando a resolução e a faixa do ranking como nos normais. Em proporções diferentes de 16:9, o comportamento existente de preservar círculos pode reservar margens.

Molduras encapsuladas em prefabs externos e estruturas não alinhadas aos eixos são recusadas quando exigem alterações não suportadas, sem substituir peças nem forçar valores silenciosamente. As peças da corrida podem manter qualquer rotação. A mensagem identifica a cena que requer revisão.
