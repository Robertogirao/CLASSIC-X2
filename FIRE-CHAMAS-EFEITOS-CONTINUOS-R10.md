# R10 — Chamas FIRE e efeitos contínuos dos elementos

## O que muda

- WATER, FIRE e ICE mantêm as mecânicas habilitadas até o encerramento da etapa, sem redução ou desligamento automático por tempo de corrida.
- WATER permite novas capturas da mesma bolinha depois da proteção, sem cota total de capturas.
- ICE não abre mais estruturas quebráveis apenas porque a corrida atingiu determinada duração. As quebras normais por impactos e apoio continuam funcionando.
- FIRE ganha chamas nas bordas à frente das bolinhas, além do brilho e das chamas traseiras. O efeito acompanha o diâmetro real, inclusive X2, e deixa o centro livre para o retrato e o número.
- As explicações nos Inspectors foram atualizadas. Campos antigos de alívio permanecem ocultos para compatibilidade com cenas salvas, mas não têm efeito.

Continuam configuráveis os interruptores de cada mecânica. Permanecem os tempos de ações individuais: descongelamento, estouro das bolhas, proteção entre capturas/combustões, explosão, renascimento, ciclos dos emissores e duração dos projéteis. Os tetos de objetos simultâneos e os mecanismos locais de liberação também permanecem. Eles não encerram o ambiente por tempo de corrida nem concedem classificação automática.

## Instalação

1. Encerre o Play e feche o Unity.
2. Extraia o ZIP na raiz do projeto CLASSIC-X2, onde fica a pasta Assets. Confirme a substituição dos nove arquivos .cs.
3. Preserve os arquivos .meta existentes. Este pacote não contém cenas, prefabs, artes, paletas ou substituições de .meta.
4. Abra o Unity e aguarde a recompilação.

Não use Import Unity Package nem o importador de capas para este ZIP. Não é necessário reconfigurar as cenas existentes ou a Oficina. O pacote é uma atualização para a versão atual com WATER, FIRE e ICE; não substitui as entregas anteriores.

## Arquivos modificados

Em `Assets/Pistas/Runtime/`: ArenaFire.cs, ArenaIce.cs, BrasasFire.cs, FisicaFire.cs, FisicaIce.cs e FisicaWater.cs.

Em `Assets/Pistas/Editor/`: InspectorFire.cs, InspectorIce.cs e InspectorWater.cs.

Nenhum arquivo novo é necessário dentro de Assets. O manifesto registra os hashes anteriores e novos dos nove scripts.

## Validação executada externamente

- Compilação dos 148 scripts locais (86 Runtime e 62 Editor) contra as bibliotecas gerenciadas do Unity 6000.4.11f1: sem erros.
- 586.625 verificações sobre o código real: atividade ambiental constante até 10.000 segundos, interruptores manuais, capturas repetidas, emissores até 600 segundos, ciclos locais de combustão/congelamento e área central livre na geometria das chamas.
- Comparação com o checkpoint: somente os nove scripts listados mudaram nas pastas Runtime/Editor; os .meta foram preservados. Os campos antigos de alívio não possuem consumidores ativos.
- Estrutura visual: duas malhas por arena compartilham o material e o atlas existentes; nenhuma malha ou material por participante. A nova camada frontal usa ordem 12, acima das bolinhas e aros existentes (10 e 11).

Não foi executado Play, renderização, teste físico nativo ou gravação no Unity neste ambiente. A aparência final, os contatos e o desempenho durante o Recorder ainda precisam da validação no Editor. Nenhuma imagem externa foi apresentada como captura real.

## Roteiro rápido no Unity

1. FIRE: provoque combustão com uma Lava Boulder ou Fire Wheel. Confira as chamas no contorno, o retrato/número visível e o acompanhamento da bolinha em movimento. Espere mais de 20 segundos: novas combustões e erupções devem continuar.
2. WATER: mantenha bolhas e correntes habilitadas por mais de 20 segundos. Confira a continuidade da resistência/correntes e novas capturas, inclusive da mesma bolinha após a proteção.
3. ICE: espere mais de 35 segundos. Nevascas e congelamento devem continuar; portas quebráveis devem depender de impactos/apoio, sem abrir apenas pelo relógio.
4. Preencha a última vaga e avance ao próximo quadro. Confira o cancelamento dos efeitos e estados temporários. Repita interrompendo e reiniciando o Play.
5. Execute Classic, Second Chance e um torneio misto. Confira que os efeitos ambientais não permanecem nos quadros seguintes e que ranking, vagas, áudio e gravação seguem o fluxo habitual.

O ritmo e a intensidade continuam sendo os valores configurados em cada quadro e obstáculo. A remoção do alívio não altera o planejamento, as regras de classificação, a geometria, a câmera ou os valores físicos individuais das bolinhas.
