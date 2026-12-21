# Rascunho-Projeto-Agent-DIO : — Análise de Vulnerabilidades

Sobre o projeto:

Este projeto faz parte de um desafio da DIO e tem como objetivo adaptar o DIO Agent para que ele possa ajudar em análises de segurança e identificação de vulnerabilidades.

A ideia é tentar fazer com que o agente não apenas encontre possíveis falhas, mas também procure entender a situação antes de sugerir alguma solução. Para isso, foram utilizados arquivos de instruções, conhecimentos e configurações que ajudam a direcionar seu comportamento.


Objetivo:

Criar uma versão do DIO Agent voltada para estudos de cibersegurança, com foco na análise de vulnerabilidades.

A proposta é que ele consiga identificar possíveis problemas, explicar os riscos envolvidos e orientar sobre como corrigi-los, sempre considerando o contexto de cada situação.

Proposta:

O agente deve seguir algumas etapas durante uma análise:

Entender o cenário antes de começar.

Identificar possíveis vulnerabilidades.

Explicar como essas falhas podem afetar o sistema.

Avaliar os riscos e a gravidade do problema.

Apresentar sugestões para corrigir as falhas.

Verificar se a correção resolveu o problema.

A intenção é que ele se comporte como um orientador, ajudando a entender cada situação em vez de simplesmente entregar respostas prontas.


O que pretende conter:

SKILL.md - Instruções que orientam o agente durante uma análise de vulnerabilidades.

README.md da skill - Explicação sobre a finalidade e o funcionamento da skill.

security-basics.md - Conceitos básicos de segurança, como vulnerabilidades, ameaças, riscos e a tríade CIA.

persona.md - Orientações para definir como o agente deve se comportar durante as análises.

AGENTS.md - Indicação de quando a nova skill deve ser utilizada pelo agente.

Melhoria escolhida

Uma das melhorias que escolhi foi organizar as análises em um formato estruturado e claro.

Assim, sempre que o agente encontrar uma possível vulnerabilidade, deverá apresentar as informações de maneira organizada, incluindo:

Qual é o problema encontrado.

Como ele funciona.

Quais são os possíveis impactos.

Qual é a probabilidade de exploração.

Qual é a gravidade do risco.

Como o problema pode ser corrigido.

Como verificar se a correção funcionou.

Acredito que esse formato facilita a compreensão dos resultados e ajuda a comparar diferentes situações.

Como executar

Requisitos

Linux ou outro sistema compatível com o Hermes.

Python, conforme os requisitos do ambiente.

Hermes instalado e configurado.

Repositório do DIO Agent disponível no computador.

Passo a passo:

Instalar o Hermes seguindo sua documentação oficial do site.

Baixar ou clonar o repositório do DIO Agent.

Abrir o terminal dentro da pasta principal do projeto.

Executar o comando: hermes
 
(...)



Referências:

Repositório oficial do DIO Agent

Documentação do Hermes

MITRE ATT&CK

OWASP
