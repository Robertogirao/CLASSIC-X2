# ETAPA 05.3 — ICE | Frozen Crossroads — CLASSIC-X2 R8

Entrega do terceiro elemento. ICE foi implementado em código e recursos; a validação física e visual no Unity continua pendente. LIGHTNING, NATURE e EARTH permanecem para as próximas entregas.

## Instalação

1. Feche o Unity e mantenha uma cópia do projeto atual.
2. Extraia `Classic-X2-ICE-05-3-R8.zip` na raiz do CLASSIC-X2, onde ficam Assets, Packages e ProjectSettings. Substitua os quatro scripts compartilhados fornecidos. Não use Import Unity Package nem o importador de capas.
3. Reabra e aguarde a importação e a compilação. Os .meta existentes não são substituídos; os recursos novos já têm GUIDs próprios.
4. O instalador cadastra o exemplo ICE uma única vez no catálogo padrão, preservando WATER/FIRE e os demais quadros. Antes de alterar o catálogo, guarda `Backups/CLASSIC-X2-ICE-R8/Catalogo-antes-ICE.asset`. Não há Elementos.asset substituto no ZIP.
5. Se já houver uma biblioteca ICE configurada, ela não é substituída nem reativada automaticamente. Use a Oficina para adicionar o exemplo ao catálogo desejado. Se o primeiro cadastro automático não ocorrer, use `Pistas > ICE > Cadastrar quadro de exemplo`.

Base: projeto local atual com WATER, FIRE, bibliotecas R7 e molde R6.3. Não instalar este pacote sobre a versão original de bolinhas pequenas.

## Teste rápido e Oficina

Abra `Pistas > ICE > Oficina e quadros` e clique **Abrir Frozen Crossroads**. O Play direto começa com 100 bolinhas numeradas, usando o tamanho e a formação X2. Esse teste não inicia um torneio nem comprova ranking/Second Chance.

- **Novo vazio** copia a estrutura ICE, preservando câmera, arena, largada, chegada e ambiente, e remove as peças da cópia.
- **Salvar cópia e abrir** preserva a composição atual em outro arquivo.
- Os dez botões adicionam prefabs à cena. W/E/R movem, giram e escalonam; Ctrl+D duplica e Delete remove.
- No Inspector da peça, configure congelamento, parâmetros especiais e Movimento de Obstáculo quando aplicável. A estalactite usa sua própria queda e não deve receber outro controlador de movimento.
- **Verificar estrutura da cena** aponta componentes ausentes/incompatíveis. Não substitui um teste de trajetórias em Play.
- **Salvar e adicionar à biblioteca ICE** cadastra a cena sem duplicar um cadastro existente. A biblioteca pode conter vários quadros ICE, cada um com disponibilidade e limites de participantes próprios. Nenhum passa a integrar Classic ou Second Chance.

O exemplo possui 12 instâncias cobrindo os dez tipos, caminhos laterais abertos, duas estruturas quebráveis, roda, corrente, canhão, emissor e estalactite. Usa a câmera e a estrutura da referência horizontal X2, sem modificar a cena original ou os 75 quadros.

## Três mecânicas

**FREEZE:** contato com peças congelantes ou impacto de um projétil imobiliza a bolinha no mesmo local. Retrato, número, identidade e presença na corrida são preservados. Ela fica dentro de um bloco visual translúcido, sem criar um novo colisor maior. Ao descongelar, retoma a física normal a partir daquela posição e com velocidade zerada, sem bônus e sem retorno causado pelo congelamento. Contatos repetidos não estendem o temporizador.

Estados: normal → congelada → protegida → normal. A chegada encerra o estado. O mesmo evento da pista já usado pelo FIRE processa os perigos depois das chegadas válidas. Na última vaga, são cancelados os estados/efeitos antes da medição do ranking. O congelamento não concede vagas nem elimina participantes.

Se uma peça ICE móvel invadir a posição congelada, somente esse contato pode ser ignorado brevemente durante a saída, por no máximo 1,25 s. A bolinha não é teleportada; os demais contatos e os sensores continuam normais. Os pares são restaurados ao separar, vencer o prazo, classificar ou encerrar a cena. A proteção evita recongelamento imediato. O temporizador de retorno por imobilidade existente é renovado enquanto estiver congelada.

**BLIZZARD:** o Blizzard Emitter avisa e uma frente percorre a arena na direção configurada. A detecção considera o trecho percorrido entre passos e o raio da bolinha; cada onda tenta congelar cada participante uma vez. O emissor pode herdar o ambiente ou ter configuração própria. A posição da peça indica o emissor visual; a onda atravessa toda a arena, não apenas uma região em torno dele. Nenhuma onda ocorre antes da largada.

**BREAKABLE ICE:** Fragile Ice e Frozen Gate reutilizam Bloco Quebrável. Os impactos tornam as rachaduras mais visíveis; a quebra desliga o sólido e abre passagem. Apoio prolongado também pode quebrar, evitando que uma bolinha adormecida impeça a liberação. Valores são definidos na Peça Ice e aplicados ao Bloco Quebrável ao iniciar a corrida.

## Biblioteca de dez obstáculos

| Peça | Padrão e comportamento |
|---|---|
| Ice Rock | Rocha sólida; não congela. |
| Frozen Platform | Plataforma sólida que congela por contato. |
| Ice Crystal | Cristal sólido de desvio; não congela. |
| Ice Wheel | Roda congelante, giro inicial de 32°/s pelo movimento existente. |
| Frozen Chain | Corrente congelante, balanço inicial de 14° pelo movimento existente. |
| Fragile Ice | 3 impactos ou 1,3 s de apoio para quebrar; não congela. |
| Ice Cannon | Aviso e projéteis congelantes, sem impulso adicional. Contato com o corpo do canhão não congela. |
| Blizzard Emitter | Aviso e onda congelante. A peça pode ser posicionada normalmente. |
| Ice Stalactite | Aviso, queda física cinemática, colisão com participantes e recuperação temporizada; não congela por padrão. |
| Frozen Gate | Barreira quebrável: 5 impactos ou 1,3 s de apoio; não congela. |

A propriedade **Congelante** é configurável por instância. Tempo próprio substitui o tempo ambiental. Contato não propaga gelo de uma bolinha para outra. As peças são sprites volumétricos Stylized 3D com colisores 2D; os sólidos orgânicos usam contorno convexo, sem pequenas cavidades capazes de prender uma bolinha. Blocos e portões usam caixas compatíveis com o mecanismo de quebra existente.

## Controles ambientais por quadro

Selecione **Editar ambiente no Inspector** na Oficina.

| Grupo | Controles / padrão |
|---|---|
| Freeze | Ativar; duração 1,35 s (0,25–4); proteção 1,8 s (0,5–6). |
| Blizzard | Ativar; intervalo 8,5 s; aviso 0,85 s; velocidade 6,5; largura 0,45; direção 0° = direita, 90° = acima; intervalos fixos/aleatórios. Requer emissor. |
| Projéteis | Ativar; teto global 18 (máximo 40). Cada canhão possui frequência, direção local, velocidade, vida e teto simultâneo próprios. |
| Quebra | Ativar gelo quebrável; impactos e apoio configurados em cada peça. |
| Estalactites | Ativar; cada peça tem atraso, aviso, duração, intervalo e limite de velocidade da queda. |
| Segurança | Redução de perigos após 20 s, duração de 8 s. Intervalos aumentam e congelamentos encurtam; ao terminar, novos congelamentos deixam de ocorrer. |
| Liberação | Após 30 s abre o gelo ICE quebrável restante. Zero desativa essa abertura por tempo; os limites válidos são normalizados para 6–120 s quando positivos. |
| Visual | Intensidade 0,72, ajustável de 0,15 a 1. Não altera a física. |

As configurações ficam na cena, sem ScriptableObject ambiental compartilhado. Os limites efetivos também são aplicados em execução, não apenas nos sliders. O alívio é comum a todos, sem considerar nome, imagem, cor ou posição no ranking. Não concede classificação automática.

No exemplo, o primeiro aviso de Blizzard começa aos 1,2 s. O canhão começa seu primeiro aviso aos 2,2 s. O relógio usa o tempo da corrida, acompanhando o controle de velocidade existente. Os sorteios locais dos emissores usam uma semente derivada da largada e não alteram o plano do torneio.

## Teste no torneio

Special Stages continuam substituindo etapas normais, com exatamente 2× o corte e pelo menos duas sobreviventes; a final permanece normal com uma vaga. WATER/FIRE/ICE entram na seleção disponível. Roda, agenda, apresentação elemental, temas, DARK, Second Chance, áudio e Recorder mantêm o fluxo existente.

Para ver ICE rapidamente, prefira primeiro o Play direto. Em um torneio de teste, use 50 participantes, corte 5 e Special Stages ON. Para garantir que o evento seja ICE, deixe apenas ICE disponível temporariamente no catálogo e depois restaure as disponibilidades WATER/FIRE. Second Chance pode ficar OFF no primeiro teste e ON no seguinte. A prévia manual continua opcional.

Exemplos **externos, com biblioteca-modelo** de 75 normais (todos 2–100) e uma cena WATER/FIRE/ICE, repetição ON:

- 50 participantes, corte 5, semente 28, Special ON, Second OFF: ICE no STAGE 2.
- 100 participantes, corte 1, semente 32, ambos ON: STAGE 20 WATER → 40 Second Chance → 73 ICE → 74 Second Chance → 77 FIRE.

A biblioteca, os limites, o quadro de abertura e os filtros reais do seu projeto podem produzir outra sequência com essas sementes. Não são gravações nem comprovação de execução no Unity. Para repetição exata, mantenha os mesmos dados de catálogo/configuração e a mesma semente.

## Arquivos e decisões técnicas

Criados: Runtime/ArenaIce.cs, FisicaIce.cs, PecaIce.cs e CristaisIce.cs; Editor/OficinaIce.cs, InspectorIce.cs e InstalacaoIce.cs; os respectivos .meta; Elementos/ICE com atlas, fundo e dez prefabs; a cena ICE - Frozen Crossroads e seu .meta.

Quatro scripts compartilhados modificados:

- BlocoQuebravel.cs: duas propriedades de leitura para rachaduras/estado e um método opcional de abertura segura. Fluxo Classic preservado.
- PaletaNaPista.cs: preservação do fundo ICE, como WATER/FIRE, inclusive nas cópias de quadros.
- OficinaElemental.cs: reconhecimento do ambiente ICE, miniaturas por sprite para atlas e rejeição de peças ICE em outras categorias.
- ValidacaoDeCenaElemental.cs: validação do ambiente/sprites/sólidos ICE e exclusividade da categoria.

Nenhuma edição em Torneio.cs, TesteDaPista.cs, Bolinha.cs, planejador, molde R6.3, scripts WATER/FIRE, ranking, áudio, Recorder ou cenas existentes. Nenhum enum de tema acrescentado. ARQUIVOS-ICE-R8.json contém caminhos e hashes.

Projéteis usam um vetor reutilizado e varredura física, sem Instantiate por tiro. Os efeitos usam uma única malha/material por cena, com buffers reutilizados. Estalactites reutilizam o próprio objeto; colisões são desligadas enquanto ocultas e a recuperação aguarda espaço na origem. Não há loops de espera bloqueantes, carregamento de cena durante o efeito ou coroutines de congelamento.

## Testes efetivamente realizados

Todos os itens abaixo são **externos ao Unity Editor**:

- Compilação de 146 scripts (86 Runtime + 60 Editor), contra as bibliotecas Unity 6000.4.11f1: sem erros.
- Código real do ciclo de congelamento, varredura, alívio e relógio: 730.950 verificações, incluindo limites, contatos repetidos, 100 estados simultâneos, encerramento e 100 sementes.
- Planejador e validação do plano no motor: 2.048 planos nos quatro modos, 151.031 verificações; corte dobrado, conservação do elenco, final normal, alternância e reprodutibilidade. Biblioteca-modelo, sem corridas.
- Assets/metadados e geometria: 5.764 verificações; 10 prefabs, 12 instâncias/10 tipos no exemplo, GUIDs/referências, polígonos válidos, câmera e configuração-base preservadas; 100 formações pelo helper real, total de 5.050 posições sem sobreposição com os sólidos e envelopes de giro/balanço iniciais; caminho geométrico contínuo até a chegada.
- Comparação dos arquivos compartilhados anteriores: somente os quatro listados mudaram. Moldes, regras, bibliotecas e scripts existentes preservados.

## Limitações e validação necessária no Unity

Não existe Unity Editor executável neste ambiente. Não foram executados AssetDatabase/importação nativa, contatos físicos reais, gráficos/fontes do HUD, Play, Recorder ou torneio completo. Os testes de geometria não comprovam equilíbrio ou duração da corrida. As artes mostradas são recursos gerados, não capturas do Unity. O acabamento cinematográfico e o balanceamento final dependem da validação real.

Roteiro obrigatório no seu Unity:

1. Importar sem erros e conferir os dez sprites/prefabs na Oficina. Abrir o exemplo e testar 5, 20, 50 e 100 participantes.
2. Tocar a plataforma, roda e corrente; conferir imobilidade no mesmo local, visibilidade, proteção e retomada sem bônus/retorno por congelamento.
3. Repetir contatos durante o gelo; congelar perto de uma peça móvel e verificar a liberação. Conferir colisões normais depois.
4. Observar aviso e travessia da Blizzard; testar direção contrária, velocidade e intervalo. Desativar a nevasca e o congelamento separadamente.
5. Quebrar Fragile Ice/Frozen Gate por impactos e apoio, conferir rachaduras e abertura; alterar os limites por instância.
6. Testar projéteis e estalactites, tetos simultâneos, ocultação, recuperação e ausência de objetos acumulados.
7. Confirmar chegada perto do início/fim do gelo e a última vaga durante vários congelamentos. Conferir ranking e quantidade original do elenco.
8. Testar alívio e abertura por tempo: as bolinhas continuam precisando alcançar sensores válidos.
9. Salvar cópia com outro ambiente, reabrir, conferir independência; adicionar ao catálogo com limites próprios.
10. Executar Classic, Second Chance, Special Stages e ambos; incluir WATER → ICE, FIRE → ICE, ICE → Classic e ICE → Second Chance. Conferir roleta, surpresa do fundo, corte dobrado, retornos e final normal.
11. Interromper o Play durante gelo, onda e queda; reiniciar e conferir limpeza e restauração das colisões/restrições. Nenhum efeito ICE deve aparecer em outro quadro.
12. Gravar um trecho e validar desempenho, legibilidade, áudio e continuidade do Recorder.

## Restauração

Há um ZIP separado com os quatro scripts anteriores. Antes de reverter, remova somente o registro de ICE - Frozen Crossroads em Pistas > Elementos > Bibliotecas de quadros; desative ICE se não restarem quadros. Feche o Unity. Extraia o ZIP de restauração na raiz e remova apenas os arquivos novos desta entrega listados no manifesto (incluindo seus .meta e a cena de exemplo); preserve cópias/recursos ICE que você criou depois. Remova ProjectSettings/Zappy-ICE-R8.json após retirar os arquivos. Reabra o projeto.

O backup real do catálogo anterior à instalação fica em Backups/CLASSIC-X2-ICE-R8. Use-o apenas se não houver edições posteriores que precisem ser preservadas. Não substituir um catálogo atual com novos quadros por uma cópia antiga sem comparar.
