Desafio Criativo – Do Alerta à Resposta
Investigação de Achados do Amazon GuardDuty

Este projeto foi desenvolvido como parte da trilha de estudos para a certificação AWS Certified Cloud Practitioner (CLF-C02), abordando componentes e recursos de segurança da AWS.

Objetivo

Desenvolver um prompt capaz de orientar uma inteligência artificial na investigação de achados do Amazon GuardDuty, organizando hipóteses, evidências, riscos e possíveis medidas de contenção.

Cenário escolhido

O exercício utiliza como exemplo o achado:

UnauthorizedAccess:EC2/SSHBruteForce

O cenário considera uma instância EC2 que hospeda uma aplicação de homologação e apresenta tentativas suspeitas de acesso SSH.

Estrutura do projeto
prompt-investigacao-guardduty.md: prompt final desenvolvido durante os três passos do desafio.
testes-do-prompt.md: testes realizados para avaliar a qualidade e a confiabilidade das respostas.
Conceitos AWS envolvidos
Amazon GuardDuty
Amazon EC2
AWS Security Groups
AWS CloudTrail
VPC Flow Logs
Resultado esperado

Criar um processo de investigação que diferencie evidências confirmadas de hipóteses, evite conclusões precipitadas e ajude na tomada de decisões de segurança.

Projeto desenvolvido para fins educacionais.
