# CLASSIC-X2 — R7 · Bibliotecas de quadros elementais

[Baixar atualização R7](Classic-X2-Bibliotecas-Elementais-R7.zip)

Com R6 instalada, feche o Unity e extraia o ZIP na raiz do projeto, onde fica Assets. É ZIP comum, não Unity Package. Preserve os .meta.

## Usar

- **Pistas > Elementos > Bibliotecas de quadros**: coleções independentes de FIRE, WATER, ICE, LIGHTNING, NATURE e EARTH.
- Crie/salve uma pista pela Oficina WATER ou FIRE e clique em **Salvar e adicionar à biblioteca**.
- Cada quadro tem cena, ativação e limites próprios. Remover o cadastro não apaga a cena.
- O planejador escolhe o elemento e depois um quadro compatível antes do Play. A cena fica congelada no plano; não há novo sorteio durante a corrida.
- O catálogo recebido não é substituído: o cadastro antigo é aproveitado com suas cenas/limites. Os elementos futuros continuam desativados e sem novas mecânicas.
- Mais cenas de um elemento não aumentam seu peso no sorteio. As regras anteriores de repetição e a exceção do elemento único permanecem válidas.

Instruções e roteiro de teste: **BIBLIOTECAS-ELEMENTAIS-R7.md**, dentro do ZIP.

Validação externa: compilação de 138 scripts contra bibliotecas Unity 6000.4.11f1; matriz de 3.840 planos; 1.920 comparações idênticas de Classic/Second Chance com R6; 26 casos de catálogo/migração. Sem execução do Unity Editor, cenas, Inspector, física, Play ou Recorder neste ambiente. A validação local continua necessária.

## Capas e versões anteriores

[R6 — molde de capas](Classic-X2-Molde-Capas-R6.zip) · [Kit para próximos pedidos de capas](Kit-Capas-X2-v1.zip) · [R5 — layout nos 75 quadros](Classic-X2-Layout-75-Quadros-R5.zip)

R7 requer R6; R6 requer R5; R5 requer R3/R4. As entregas anteriores permanecem no repositório. Esta atualização não inclui cenas, prefabs ou mudanças de câmera, física, áudio e Recorder.
