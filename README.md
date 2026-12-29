# Observatório político: mandato da Deputada Ana Elisa (PT-MG)

**Autor:** Lucas Damasceno Pereira · cientista social e político, advogado e doutor em Relações Internacionais (USP)

Este é um sistema de monitoramento e análise política. Ele foi construído para o relatório estratégico entregue à Deputada Federal eleita Ana Elisa (PT-MG) em dezembro de 2026. Esta página apresenta o projeto. O código e os dados ficam num repositório privado, e o acesso a ele pode ser pedido aqui.

### [➜ Pedir acesso ao repositório](https://github.com/lucdamasceno/observatorio-ana-elisa-vitrine/issues/new?template=pedido-de-acesso.yml)

Se preferir, escreva para damascenoluc@gmail.com com o assunto "Acesso ao Observatório".

## O que o Observatório faz

- **Redes sociais.** Coleta, várias vezes por dia, os posts do Instagram da Deputada e de cinco perfis de comparação, e as menções a ela no X. Mede engajamento por formato e por tema e acompanha a conversa em ondas.
- **Análise de conteúdo.** Classifica os posts por tema e por narrativa, com dicionários de termos e termos emergentes (log-odds com prior de Dirichlet, Monroe, Colaresi e Quinn, 2008). Valida as classificações com amostras aleatórias lidas à mão e separa homônimos. Um modelo de linguagem (LLM) também classificou os posts e ajudou no código e na leitura dos resultados. O autor revisou o que o modelo fez.
- **Violência política.** Faz a triagem de ameaças e ofensas e preserva as evidências com cadeia de custódia (hash, data da coleta e URL), para a assessoria jurídica.
- **Congresso.** Calcula, voto a voto, o índice de convergência de cada deputado com a Federação PT-PCdoB-PV, a partir da API de Dados Abertos da Câmara. Acompanha também a tramitação das proposições de interesse na Câmara e no Senado.
- **Imprensa.** Coleta, sem duplicatas, as matérias que citam a Deputada.
- **Relatório semanal.** Gera um relatório automático a cada semana, com indicadores, temas, narrativas de risco e alertas.

## Como funciona

- Python, com coletores agendados no GitHub Actions.
- Os dados são guardados em JSON Lines, num ramo separado do código.
- Fontes: API da Meta (Instagram), API do X, Google Notícias e APIs de dados abertos da Câmara e do Senado.

## Privacidade e LGPD

Contas de pessoas comuns são pseudonimizadas na coleta (LGPD, art. 13). Só perfis públicos aparecem pelo nome. Os dados coletados e as evidências de ameaças não são publicados. Por isso o repositório do Observatório é privado.

## Como pedir acesso

1. Abra um [pedido de acesso](https://github.com/lucdamasceno/observatorio-ana-elisa-vitrine/issues/new?template=pedido-de-acesso.yml). O pedido fica visível nesta página, então não coloque nele dados pessoais além do seu usuário do GitHub.
2. Diga quem é e para que precisa do acesso.
3. Se o pedido for aprovado, você recebe um convite do GitHub como colaborador, só com permissão de leitura.
