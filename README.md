# Requisitos funcionais do InovaTech

## RF01 (Obrigatório): cadastrar paciente
O sistema deve permitir cadastrar um paciente com nome completo e data de nascimento (obrigatórios) e telefone (opcional). Não pode existir outro paciente com o mesmo nome e a mesma data de nascimento.
Aceite: cadastro válido é gravado e aparece na busca; cadastro com campo obrigatório vazio ou repetido é recusado com mensagem.

## RF02 (Obrigatório): buscar paciente por nome
A busca aceita parte do nome.
Aceite: ao digitar parte do nome de um paciente de teste, ele aparece na lista com nome e data de nascimento.
Depende de: RF01.

## RF03 (Obrigatório): registrar agendamento
O agendamento é ligado a um paciente cadastrado, com data, horário e tipo de atendimento. Não pode haver outro agendamento com status "agendado" na mesma data e horário.
Aceite: horário livre é gravado; horário ocupado é recusado com aviso na tela.
Depende de: RF01 e RF02.

## RF04 (Obrigatório): exibir a fila do dia
A fila mostra os agendamentos de uma data, em ordem de horário, apenas com status "agendado".
Aceite: três agendamentos de teste no mesmo dia aparecem do menor para o maior horário.
Depende de: RF03.

## RF05 (Desejável): cancelar agendamento
O cancelamento muda o status para "cancelado" e não exclui o registro.
Aceite: o agendamento cancelado sai da fila do dia e continua guardado no banco.
Depende de: RF03 e RF04.
