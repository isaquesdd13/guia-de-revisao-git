# guia-de-revisao-git

Mini guia de revisão de Versionamento e Colaboração.

## Integrantes
- Aluno A: Isaque dos Santos
- Aluno B: Breno Miguel

## O que tem aqui
- glossario.md: oito termos de versionamento
- github-flow.md: os seis passos do fluxo
- combinados.md: o dia de estudo da dupla

## Nossas respostas

### 1. O diff
No commit de ajuste, "**Merge:** a junção de um branch com a main." estava em vermelho e "**Merge:** juntar as mudanças de um branch na main." estava em verde. Vermelho indica a linha que foi removida e verde indica o que foi acrescentado.

### 2. O conflito
Conflito é quando duas pessoas mudam a mesma linha de jeitos diferentes, e o Git não sabe qual versão manter. O primeiro marcador (`<<<<<<<`) mostra a versão da nossa branch. O `=======` separa as duas versões, e o `>>>>>>>` mostra a versão que já estava na main. O texto final ficou "Dia de estudo: terça e quinta", porque oferece maior oportunidade de aprendizado.

### 3. A revisão
Comentário para o Aluno B: 'Os seis passos estão em ordem, e a explicação de por que não editar na main ficou bem clara! Só o passo 1 ainda está vago: "Atualiza a main" não diz como. Sugiro algo como "Puxa as últimas mudanças da main antes de começar". Pode ajustar?"
Comentário para o Aluno A: "As definições estão claras! Só a de merge ainda ficou confusa: "a junção de um branch com a main" não diz quem recebe o quê. Sugiro escrever que merge é juntar as mudanças de um branch na main. Pode ajustar?'
Foram específicos, sugeriram solução e reconheceram algo bom. Antes: Request changes. Depois: Approve.

### 4. Segurança
Se alguém publicasse um telefone neste repositório e apagasse no commit seguinte, a informação não estaria segura, pois o histórico é público e fica salvo. Senhas pessoais e fotos de colegas não autorizadas nunca devem ser publicadas.
