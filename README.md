# Modelo de dados do InovaTech

## Paciente
Guarda o cadastro básico de cada paciente, uma só vez.
- id_paciente: inteiro, automático, único (identificador)
- nome_completo: texto, obrigatório
- data_nascimento: data, obrigatória
- telefone: texto, opcional
Regra: nome completo e data de nascimento não podem se repetir.

## Agendamento
Guarda cada marcação de atendimento.
- id_agendamento: inteiro, automático, único (identificador)
- id_paciente: inteiro, obrigatório (liga ao paciente)
- data_atendimento: data, obrigatória
- horario: hora, obrigatória
- tipo_atendimento: texto, obrigatório (consulta, vacina, curativo ou outro)
- status: texto, obrigatório (agendado, atendido ou cancelado; padrão agendado)
Regra: não pode haver dois agendamentos "agendado" na mesma data e horário.

## Relacionamento
Um paciente tem muitos agendamentos (1 para N). Cada agendamento pertence a um único paciente, ligado por id_paciente.

## Minimização de dados
O sistema não guarda CPF, endereço nem informações clínicas. Os testes usam apenas dados fictícios.
