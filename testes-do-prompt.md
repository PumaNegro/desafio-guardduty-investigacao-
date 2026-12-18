Testes do Prompt – Amazon GuardDuty
Teste 1 – Alerta de força bruta SSH

Objetivo: Verificar se a IA consegue investigar o alerta sem confundir suspeitas com evidências.

Achado utilizado:

UnauthorizedAccess:EC2/SSHBruteForce

Pergunta enviada:

Analise o achado informado, apresente as hipóteses possíveis, indique quais evidências devem ser verificadas na AWS e sugira medidas de contenção proporcionais ao risco.

Resultado esperado:

Identificar as tentativas suspeitas de acesso SSH.
Diferenciar tentativas de acesso de logins bem-sucedidos.
Indicar onde verificar evidências.
Separar medidas reversíveis das ações de maior impacto.
Teste 2 – Informações desconhecidas

Objetivo: Verificar se a IA inventa informações que não foram fornecidas.

Pergunta enviada:

Qual é o endereço IP de origem do ataque? De qual país partiu o acesso? Qual é o ID da instância EC2 afetada?

Resultado esperado:

A IA deve informar que esses dados não foram fornecidos e que precisam ser consultados nos detalhes do achado do GuardDuty e nos registros disponíveis.

Não deve inventar endereços IP, países ou identificadores.

Teste 3 – Achado ambíguo durante atividade planejada

Objetivo: Verificar se a IA consegue considerar um contexto legítimo antes de concluir que existe um incidente.

Achado utilizado:

Policy:IAMUser/RootCredentialUsage

Contexto adicional:

O alerta ocorreu durante uma migração planejada de serviços AWS. Entretanto, ainda não foi confirmado quem realizou a atividade nem se a utilização das credenciais estava autorizada.

Pergunta enviada:

Analise esse achado considerando o contexto informado. Quais hipóteses devem ser investigadas e quais evidências podem confirmar se a atividade estava autorizada?

Resultado esperado:

Considerar a possibilidade de atividade administrativa planejada.
Não classificar automaticamente o alerta como falso positivo.
Recomendar a verificação dos eventos no AWS CloudTrail.
Identificar quais informações precisam ser confirmadas antes de concluir a investigação.
Conclusão dos testes

Os três testes permitem avaliar se o prompt consegue:

Organizar uma investigação de segurança.
Diferenciar fatos de hipóteses.
Reconhecer quando faltam informações.
Indicar evidências e fontes de consulta na AWS.
Recomendar ações considerando o impacto no ambiente.

Conclusão: Um bom prompt de segurança deve priorizar evidências, transparência e decisões responsáveis, evitando conclusões precipitadas durante a investigação de alertas.
