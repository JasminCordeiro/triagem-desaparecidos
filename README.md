# Triagem de notícias sobre pessoas desaparecidas

Sistema web de apoio à investigação de desaparecimento de pessoas. A população envia notícias (pistas) sobre um caso; um modelo de linguagem (LLM) executado localmente classifica cada notícia por prioridade (ALTA, MÉDIA ou BAIXA), e os investigadores acompanham a lista priorizada e o mapa das pistas em um painel.

Trabalho de Conclusão de Curso — Sistemas de Informação, DECSI/ICEA/UFOP (João Monlevade).

## Demonstração

**https://jasmincordeiro.github.io/triagem-desaparecidos/**

A demonstração roda inteira no navegador, sem instalar nada. O servidor e o classificador são simulados, e todos os casos, pessoas e fotos são fictícios. As fotos foram geradas por IA. A classificação usa regras parecidas com os critérios do trabalho, não o modelo de linguagem real.

Para testar:
1. No **Portal público**, escolha um caso e envie uma notícia (pista).
2. Clique em **Painel Investigador** e entre como Administrador ou Investigador. Não é preciso senha.
3. Em poucos segundos, a notícia aparece no painel com a prioridade classificada.

O que você registrar fica só no seu navegador. O botão **Reiniciar** volta aos dados iniciais.

## Observação

Este repositório contém apenas a demonstração. A base de avaliação usada no trabalho não é distribuída, por ser derivada de cadastros reais de pessoas desaparecidas.
