# Casos de teste dia a dia

Cinco estudos autorais de QA manual para uma biblioteca comunitária imaginária. Os dados são inventados. Os roteiros foram escritos para prática e ainda não foram executados.

## Segunda · CT-01 | Reserva da última unidade
**Risco:** duas pessoas receberem confirmação para o mesmo exemplar.
**Pré-condição:** título fictício “O Jardim de Papel” com um exemplar disponível. Duas contas de teste em sessões distintas.
1. Abra o mesmo título nas duas sessões.
2. Confirme a reserva na primeira sessão.
3. Sem recarregar a página, tente reservar na segunda.
**Esperado:** a primeira sessão exibe uma reserva ativa. A segunda informa indisponibilidade. A área de reservas da segunda conta continua vazia.

## Terça · CT-02 | Limite de empréstimos
**Risco:** aceitar empréstimo acima do limite ou bloquear antes da hora.
**Pré-condição:** limite fictício de três empréstimos ativos. Conta de teste com dois empréstimos e dois títulos disponíveis.
1. Registre o empréstimo do primeiro título e confira o total.
2. Tente registrar o segundo título.
3. Devolva um dos três itens. Tente registrar novamente o segundo título.
**Esperado:** o primeiro empréstimo é aceito e o total chega a três. A tentativa seguinte é bloqueada sem criar registro. Após a devolução, a nova tentativa é aceita e o total volta a três.

## Quarta · CT-03 | Renovação com fila de espera
**Risco:** prorrogar o empréstimo e atrasar o atendimento de quem está na fila.
**Pré-condição:** livro em dia, com renovação disponível e uma pessoa na fila. Prepare um segundo empréstimo equivalente sem fila para comparação.
1. Anote o vencimento dos dois empréstimos.
2. Tente renovar o primeiro. Reabra os detalhes.
3. Renove o segundo e confira o novo prazo.
**Esperado:** o primeiro mantém o vencimento e informa a existência da fila. O segundo é renovado por sete dias, conforme a regra fictícia.

## Quinta · CT-04 | Cancelamento de reserva com atualização da lista
**Risco:** deixar uma reserva cancelada na lista de retirada.
**Pré-condição:** conta com duas reservas distintas aguardando retirada.
1. Abra os detalhes da primeira reserva e selecione Cancelar.
2. Feche o diálogo sem confirmar e confira as duas reservas.
3. Abra novamente, confirme o cancelamento e recarregue a página.
**Esperado:** fechar o diálogo preserva as duas reservas. Após confirmar, apenas a segunda permanece na lista de retirada. A primeira consta como cancelada no histórico.

## Sexta · CT-05 | Aviso de devolução no limite de 24 horas
**Risco:** avisar com antecedência incorreta ou enviar avisos repetidos.
**Pré-condição:** relógio controlável em ambiente de teste, caixa de e-mail de teste e empréstimo com vencimento em 12/12 às 15h no horário de Fortaleza.
1. Às 14h59 do dia 11/12, execute a rotina de lembretes e verifique a caixa de teste.
2. Às 15h, execute a rotina novamente e confira destinatário, título e vencimento.
3. Execute a rotina mais uma vez e conte os lembretes do mesmo empréstimo.
**Esperado:** nenhum aviso na primeira execução. O aviso chega na segunda com dados corretos. A terceira execução mantém apenas um aviso.

Para registrar uma execução, guarde a versão do ambiente, a data, o resultado obtido e uma evidência com dados de teste.
