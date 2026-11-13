# Recolha do painel das clínicas

Só um fluxo do GitHub Actions: de hora a hora (e quando se carrega em
"Atualizar" no painel), vai buscar o código ao repositório privado, recolhe o
estado de cada clínica e publica o painel **cifrado** (só se lê com a
palavra-passe do painel).

Este repositório é público só para os minutos do Actions serem grátis. Aqui
não há código da app, nem chaves (estão nos segredos do Actions, que o GitHub
nunca mostra), nem dados: o registo de cada corrida diz só "Feito." ou
"Falhou.".
