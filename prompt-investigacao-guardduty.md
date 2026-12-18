Investigação de Achados do Amazon GuardDuty
Objetivo

Criar uma análise organizada de alertas do Amazon GuardDuty, identificando possíveis ameaças, evidências necessárias e recomendações de segurança, sem inventar informações ou assumir conclusões sem comprovação.

Prompt de investigação

Você é um analista de segurança em nuvem e vai me ajudar a investigar um achado do Amazon GuardDuty.

1. Descrição do achado
Tipo: UnauthorizedAccess:EC2/SSHBruteForce
Recurso afetado: Instância EC2 em uma sub-rede pública, responsável por hospedar uma aplicação de homologação.
Severidade: 8.0, alta (exemplo ilustrativo; confirmar no console).
Quando: Entre 02h10 e 03h40, horário de Brasília (período ilustrativo).
Descrição: Foram identificadas diversas tentativas de acesso SSH na porta 22, originadas de um endereço IP externo, indicando uma possível tentativa de acesso não autorizado.
2. Público-alvo

Quem vai ler a análise é o responsável pela infraestrutura de TI, que possui conhecimentos básicos de AWS e Linux e está começando a trabalhar com segurança em nuvem.

3. Objetivo da investigação

Produzir uma análise clara do alerta, identificar possíveis riscos e recomendar medidas de segurança para ajudar a decidir quais ações devem ser tomadas.

4. Contexto do ambiente

Até onde consigo confirmar:

A instância EC2 hospeda uma aplicação de homologação utilizada pela equipe de desenvolvimento e testes.
Se a instância ficar indisponível, a equipe de QA poderá ter suas atividades interrompidas, mas os clientes não serão afetados.
O acesso normalmente é realizado pela equipe de desenvolvimento utilizando SSH.
O Security Group permite acesso pela porta 22, mas ainda é necessário confirmar quais endereços IP estão autorizados.
Ainda não confirmei se o CloudTrail e os VPC Flow Logs estão habilitados.
Não verifiquei se alguma tentativa de acesso teve sucesso.
Também preciso verificar se o endereço IP de origem aparece em outros achados do GuardDuty.

Não considere informações não verificadas como fatos confirmados.

5. Formato obrigatório da resposta

Organize a investigação sempre nesta ordem:

Descrição do alerta: explique em linguagem simples o que o achado indica.
Hipóteses: apresente as possíveis explicações, diferenciando fatos de hipóteses.
Evidências: para cada hipótese, indique quais evidências podem confirmá-la ou descartá-la e onde encontrá-las na AWS, mencionando os serviços e registros relevantes.
Contenção: apresente medidas recomendadas, separando ações reversíveis de ações com impacto elevado ou difícil reversão.
Informações pendentes: liste os dados que ainda precisam ser verificados para concluir a investigação.
6. Regras e limitações
Utilize somente as informações fornecidas e os dados efetivamente disponíveis.
Nunca invente IDs de instâncias, endereços IP, contas AWS, horários ou configurações.
Identifique claramente como hipótese qualquer informação ainda não confirmada.
Nunca classifique um alerta como falso positivo sem apresentar evidências que sustentem essa conclusão.
Não confunda uma tentativa de acesso com um acesso efetivamente realizado.
Antes de recomendar uma ação que possa interromper serviços, bloquear acessos, excluir recursos ou revogar credenciais, explique o possível impacto.
Priorize medidas reversíveis e proporcionais ao risco.
Indique os serviços AWS adequados para verificar cada informação, como Amazon GuardDuty, AWS CloudTrail, VPC Flow Logs, EC2 e Security Groups.
Se faltar alguma informação importante, explique exatamente o que precisa ser obtido.
Não apresente suposições como resultados de uma investigação real.
7. Regra final

Se algum dado necessário para concluir a investigação não estiver disponível, pergunte antes de apresentar uma conclusão definitiva.

A investigação deve ser baseada em evidências, apresentar incertezas de maneira transparente e permitir que o responsável pela infraestrutura tome uma decisão consciente e justificada.
