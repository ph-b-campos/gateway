# Gateway: Casos de Uso

**Disciplina:** EEL873, Engenharia de Software (UFRJ, prof. Geraldo Xexéo), 2026/2

**Grupo:** Pedro Henrique Batista Campos, Guilherme Cerqueira Lopes e Maria Fernanda Debatin

Este documento traz o diagrama de casos de uso do Gateway e a descrição completa de três deles, uma por integrante do grupo.

## Diagrama de casos de uso

![Diagrama de casos de uso do Gateway](casos-de-uso.svg)

O Gateway é a fronteira do sistema. À esquerda estão os atores com objetivos; à direita, os sistemas externos com que o Gateway se comunica. Não há relações `«include»`, `«extend»` ou de generalização entre os casos de uso.

| Ator | Casos de uso |
|---|---|
| Projetista | Montar lista de componentes |
| Responsável por Compras | Montar carrinhos, Registrar compra |
| Gerente | Definir limites da compra |
| Financeiro | Consultar carrinhos |
| Responsável pelo Estoque | Confirmar recebimento |
| `«actor»` API de Fornecedor | Montar lista de componentes |
| `«actor»` Sistema de Estoque | Montar lista de componentes, Registrar compra, Confirmar recebimento |

## Montar lista de componentes

**Descrição feita por:** Pedro Henrique Batista Campos

**Ator principal:** Projetista

**Atores secundários:** Sistema de Estoque, API de Fornecedor

**Interessados:** Responsável por Compras, Responsável pelo Estoque, Gerente e Financeiro.

**Gatilho:** um novo projeto de placa foi fechado e precisa ter seus componentes comprados.

**Pré-condições**

- O projetista está autenticado.
- O projeto de placa está finalizado, com os componentes definidos.

**Pós-condições de sucesso**

- Há uma lista salva com a quantidade necessária, a quantidade em estoque e a quantidade a comprar de cada componente.
- Cada item a comprar tem as ofertas encontradas, e os itens sem oferta estão marcados como pendentes.

### Fluxo principal

1. O projetista inicia uma nova lista para o projeto.
2. O projetista envia a lista de componentes e informa quantas placas serão montadas.
3. O sistema verifica que cada componente está identificado por part number.
4. O sistema calcula a quantidade necessária de cada componente.
5. O sistema consulta o Sistema de Estoque e recebe a quantidade disponível de cada item.
6. O sistema calcula a quantidade a comprar de cada item.
7. O sistema consulta as APIs dos fornecedores e recebe preço e disponibilidade dos itens que faltam.
8. O sistema apresenta a lista com item, quantidade necessária, estoque, quantidade a comprar e ofertas.
9. O projetista confirma a lista.
10. O sistema salva a lista e informa a conclusão.

### Fluxos alternativos

**3a.** Um ou mais componentes estão sem part number.

- 3a.1 O sistema indica os componentes sem part number.
- 3a.2 O projetista informa o part number de cada um ou retira o componente da lista.
- 3a.3 Volta ao passo 3.

**5a.** O Sistema de Estoque não responde.

- 5a.1 O sistema informa ao projetista que o Sistema de Estoque não respondeu.
- 5a.2 Termina com erro, sem salvar a lista.

**7a.** Uma API de fornecedor não responde.

- 7a.1 O sistema informa ao projetista qual fornecedor não respondeu.
- 7a.2 Segue no passo 8 com os fornecedores que responderam.

**7b.** Nenhuma API de fornecedor responde.

- 7b.1 O sistema informa ao projetista que nenhum fornecedor respondeu.
- 7b.2 Termina com erro, sem salvar a lista.

**7c.** Um item não é ofertado por nenhum fornecedor.

- 7c.1 O sistema marca o item como pendente.
- 7c.2 O sistema informa ao projetista qual item ficou pendente.
- 7c.3 Segue no passo 8.

**9a.** O projetista precisa corrigir a lista.

- 9a.1 O projetista corrige os componentes ou o número de placas.
- 9a.2 Volta ao passo 3.

## Montar carrinhos

**Descrição feita por:** Maria Fernanda Debatin

**Ator principal:** Responsável por Compras

**Atores secundários:** nenhum

**Interessados:** Projetista, Gerente, Financeiro e Fornecedores.

**Gatilho:** a lista de componentes de um projeto ficou pronta e as peças que faltam precisam ser compradas.

**Pré-condições**

- O responsável por compras está autenticado.
- A lista de componentes está montada, com os itens que faltam e as ofertas de cada um.
- O orçamento limite e o prazo máximo da compra estão definidos.

**Pós-condições de sucesso**

- Há um carrinho salvo por fornecedor, com itens, quantidades, preços e total, pronto para pedido.
- Os itens sem oferta suficiente estão registrados como pendentes.

### Fluxo principal

1. O responsável por compras escolhe o projeto cujas peças quer comprar.
2. O sistema apresenta os itens a comprar e, para cada um, as ofertas com fornecedor, preço unitário, quantidade disponível e prazo estimado.
3. O responsável por compras escolhe uma oferta para cada item.
4. O sistema verifica que cada oferta escolhida cobre a quantidade necessária.
5. O sistema agrupa os itens por fornecedor e calcula o total de cada carrinho.
6. O sistema verifica que cada carrinho atende ao pedido mínimo do fornecedor.
7. O sistema verifica que o total da compra está dentro do orçamento limite.
8. O sistema verifica que os prazos de entrega estão dentro do prazo máximo.
9. O sistema apresenta os carrinhos com itens, quantidades, preços unitários, totais e fornecedores.
10. O responsável por compras confirma os carrinhos.
11. O sistema salva os carrinhos como prontos para pedido e informa a conclusão.

### Fluxos alternativos

**2a.** Um item não tem oferta.

- 2a.1 O sistema marca o item como pendente.
- 2a.2 Segue no passo 3 com os demais itens.

**4a.** A oferta escolhida não cobre a quantidade.

- 4a.1 O sistema informa o saldo que falta.
- 4a.2 O responsável por compras escolhe outra oferta ou divide a quantidade entre fornecedores.
- 4a.3 Volta ao passo 4.

**6a.** Um carrinho fica abaixo do pedido mínimo.

- 6a.1 O sistema informa o valor ou a quantidade que falta.
- 6a.2 O responsável por compras troca de fornecedor ou aumenta a quantidade.
- 6a.3 Volta ao passo 5.

**7a.** O total passa do orçamento limite.

- 7a.1 O sistema informa o valor excedente.
- 7a.2 O responsável por compras troca ofertas.
- 7a.3 Volta ao passo 4.

**7b.** Nenhuma combinação cabe no orçamento.

- 7b.1 O responsável por compras encerra a montagem.
- 7b.2 Termina com erro, sem salvar carrinhos.

**8a.** Uma oferta passa do prazo máximo.

- 8a.1 O sistema indica os itens atrasados.
- 8a.2 O responsável por compras escolhe outra oferta.
- 8a.3 Volta ao passo 4.

## Registrar compra

**Descrição feita por:** Guilherme Cerqueira Lopes

**Ator principal:** Responsável por Compras

**Atores secundários:** Sistema de Estoque

**Interessados:** Responsável pelo Estoque, Financeiro, Projetista e Gerente.

**Gatilho:** um pedido foi feito ao fornecedor, fora do Gateway.

**Pré-condições**

- O responsável por compras está autenticado.
- Há um carrinho salvo, pronto para pedido.
- O orçamento limite da compra está definido.

**Pós-condições de sucesso**

- A compra está registrada com número do pedido, data, itens e valores.
- Os itens comprados constam como "a caminho" no Sistema de Estoque.
- O carrinho está marcado como comprado.

### Fluxo principal

1. O responsável por compras seleciona o carrinho que deu origem ao pedido.
2. O sistema apresenta o fornecedor, os itens, as quantidades, os preços e o total.
3. O responsável por compras confirma as quantidades e os preços efetivamente comprados.
4. O sistema verifica que as quantidades são maiores que zero.
5. O sistema verifica que o total está dentro do orçamento limite.
6. O responsável por compras informa o número do pedido, a data da compra e a previsão de entrega.
7. O sistema verifica que o número do pedido ainda não foi registrado para esse fornecedor.
8. O sistema envia os itens comprados ao Sistema de Estoque como "a caminho".
9. O Sistema de Estoque confirma a atualização.
10. O sistema registra a compra, marca o carrinho como comprado e informa a conclusão.

### Fluxos alternativos

**1a.** O carrinho já foi registrado como comprado.

- 1a.1 O sistema apresenta o registro existente.
- 1a.2 Termina sem criar outro registro.

**3a.** A compra saiu diferente do carrinho.

- 3a.1 O responsável por compras corrige as quantidades e os preços.
- 3a.2 O sistema recalcula o total e marca como pendente o que não foi comprado.
- 3a.3 Segue no passo 4.

**4a.** Um item está com quantidade zero.

- 4a.1 O sistema retira o item da compra e o marca como pendente.
- 4a.2 Volta ao passo 4.

**5a.** O total passa do orçamento limite.

- 5a.1 O sistema informa o valor excedente.
- 5a.2 O responsável por compras confirma o registro.
- 5a.3 Segue no passo 6.

**6a.** O fornecedor não informou a previsão de entrega.

- 6a.1 O sistema marca a previsão como indisponível.
- 6a.2 Segue no passo 7.

**6b.** A data da compra é posterior ao dia de hoje.

- 6b.1 O sistema informa que a data é inválida.
- 6b.2 O responsável por compras corrige a data.
- 6b.3 Volta ao passo 6.

**7a.** O número do pedido já está registrado para esse fornecedor.

- 7a.1 O sistema apresenta o registro existente.
- 7a.2 O responsável por compras corrige o número.
- 7a.3 Volta ao passo 7.

**9a.** O Sistema de Estoque não confirma.

- 9a.1 O sistema informa a falha.
- 9a.2 Termina com erro, sem registrar a compra.
